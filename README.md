# zcash-ansible

The Ansible playbooks Encapsulate uses to run Zcash Crosslink nodes and finalizers on the Crosslink v23 Feature Net (`crosslink_featurenet_20261001`), and a service that converts a finalizer's commission into bonds.

Our finalizer, Encapsulate, runs on these playbooks. You can see it on Holdfast, our explorer: https://holdfast.crosslink.encapsulate.xyz

## What it sets up

`setup_node.yml` (role `node`), on every host with `type: validator`:

- **Firewall (ufw):** denies incoming traffic by default, opens the P2P port to everyone and the metrics port to the monitoring server only.
- **User and directories:** a system user with no login shell, and `bin`, `config`, `data`, `lib`, `log` and `key` under `/opt/<service>`.
- **Config:** `config.toml` from `roles/node/templates/testnet/config.toml.j2`.
- **Binary:** `zebrad` from the [ShieldedLabs/crosslink_monolith releases](https://github.com/ShieldedLabs/crosslink_monolith/releases), at the version in `group_vars/testnet.yml`.
- **glibc:** the playbook pins Ubuntu's glibc 2.43 (the binary needs 2.39 or newer). On a host with an older one, the playbook downloads Ubuntu's `libc6` package (checksum pinned), unpacks it into `lib/` and starts `zebrad` through the loader that ships with it. The host's own libc is left alone. The binary also links the host's libstdc++ and needs `GLIBCXX_3.4.32` (Ubuntu 24.04 or newer); the playbook stops before changing anything on a host that has less.
- **Seed:** v20 keeps `secret.seed` (the wallet and finalizer keys) outside the chain data, in `/opt/<service>/key` (`crosslink.seed_file`), readable by the service user only. On a host that still has it in the chain cache, the playbook stops the node and runs `zebrad migrate-seed` once: it renames the chain data folder, copies the seed, checks the copy and then deletes the old one. With `fetch_vault_secrets=true`, it restores the seed from HashiCorp Vault before the first start.
- **Service:** a systemd unit with a CPU quota, a 64 GB memory limit and a log file.

`setup_autoconvert.yml` (role `autoconvert`), only on hosts with `autoconvert: true`:

- A systemd service, `<service>-autoconvert`. Whenever the finalizer's reward bank holds enough, it converts the commission into bonds on the same finalizer, 1 cTAZ at a time, and waits for each conversion to be mined before sending the next.
- It runs as its own user, with its own copy of the seed, so nobody needs sudo on the server for it.
- The node needs the seed to sign each conversion, so the script talks only to the node's RPC on localhost, and systemd blocks the service from reaching anything else. The seed is only ever piped, never put on a command line or printed. The node's replies repeat the seed, so the script logs only a result code.
- It refuses to start if the node sets `explicit_bft_key_seed`, since the finalizer key then doesn't come from `secret.seed`.
- `-e autoconvert_dry_run=true` checks everything and sends nothing.

`setup_autostake.yml` (role `autostake`), only on hosts with `autostake: true`:

- A systemd service, `<service>-autostake`. Whenever the node's wallet holds more than a reserve (1 cTAZ, for the auto-convert's fees), it stakes the rest into new bonds on one finalizer, and waits for each bond to be mined before sending the next. Bonds are paid from shielded notes only: transparent funds count once the wallet has shielded them, which it does by itself. One bond spends at most 20 notes, so a wallet split into many small notes stakes smaller bonds.
- Consensus only takes new bonds inside the staking window (`block_height % 10368 < 3456`, one day in three), so outside it the script waits and logs the block the next window opens at. The auto-convert has no such limit.
- Bonds must be a power of 10 zats, so each bond is the largest that fits, from 1 to 100 cTAZ (`group_vars/testnet.yml`). 888 cTAZ becomes 8 bonds of 100, 8 of 10 and 8 of 1.
- Bond rewards already compound by themselves (the chain adds them to each bond), so this is for what the wallet receives: mining or anything sent to it.
- The node's own wallet signs each bond, so it needs no seed. systemd still keeps it to the node's RPC on localhost.
- `-e autostake_dry_run=true` checks everything and sends nothing.

## Layout

```
.
├── ansible.cfg                 # SSH user and key, inventory path
├── collections/requirements.yml
├── group_vars/
│   ├── all.yml                 # ports, monitoring server, SSH port
│   ├── testnet.yml             # network, release version, glibc, auto-convert amounts
│   └── vault.yml               # Ansible Vault: the HashiCorp Vault URL
├── inventory/testnet.yml       # hosts and per-host settings
├── roles/
│   ├── node/                   # zebrad, config, glibc, systemd
│   ├── autoconvert/            # commission into bonds
│   ├── autostake/              # wallet funds into bonds
│   └── common/                 # systemd handlers
├── tasks/                      # ufw, users and directories, Vault secrets
├── setup_node.yml
├── setup_autoconvert.yml
└── setup_autostake.yml
```

## Requirements

- Ansible, with `community.general` for ufw (it comes with the `ansible` package) and `community.hashi_vault`:
  `ansible-galaxy collection install -r collections/requirements.yml`
- Ubuntu hosts (the playbooks use `apt`, `ufw` and `dpkg-deb`).
- SSH as `ansible` with the key `~/.ssh/ansible` on port 8192 (`ansible.cfg`, `group_vars/all.yml`). Change these to match your servers.
- `curl` and `jq` on a host that runs the auto-convert or the auto-stake.

## Configuration

Per host, in `inventory/testnet.yml`:

| Variable | Meaning |
|---|---|
| `type` | `validator` |
| `cpu_quota` | systemd `CPUQuota`, e.g. `"800%"` for eight cores |
| `internal_miner_threads` | threads for the built-in miner |
| `parallel_cpu_threads` | threads for block verification |
| `rpc_tailnet` | `true` binds the RPC on every interface so other machines can reach it over Tailscale. ufw's default deny still keeps it closed on the public interface. Otherwise the RPC listens on 127.0.0.1 only |
| `autoconvert` | `true` to run the auto-convert on this host |
| `autoconvert_finalizer` | the finalizer's `zfinv1…` address (134 characters), as `get_tfl_roster_zats` shows it in `finalizer_address` |
| `autostake` | `true` to run the auto-stake on this host |
| `autostake_finalizer_address` | the finalizer to stake to, as its `zfinv1…` address (134 characters). A finalizer node logs its own as `finalizer address: zfinv1…` |

Shared settings:

- `group_vars/all.yml`: ports (P2P 8788, metrics 8789, RPC 8790, and 12002 for Crosslink's own peer network), the monitoring server allowed to scrape metrics, and the SSH port.
- `group_vars/testnet.yml`: the network name, the release version, the glibc package, and the auto-convert amount, fee margin and timings.
- `roles/node/templates/testnet/config.toml.j2`: the node config. It mines to Encapsulate's address (`miner_address`), so change that to yours. The BFT and P2P peers are Shielded Labs' seed nodes for the Feature Net.

## Secrets

- `secret.seed` is the node's wallet and finalizer key. Back it up: since v20 it is outside the chain data, so deleting the chain data no longer deletes it, and the node refuses to start with a new one when the chain data exists but the seed doesn't. The playbooks read it from HashiCorp Vault (KV v2), mount `<env>`, path `<project>/<org>/<type>/secret.seed`, stored base64-encoded. With our inventory that's `testnet` and `zcash/encapsulate/validator/secret.seed`. The token comes from the `VAULT_TOKEN` environment variable.
- `group_vars/vault.yml` holds the Vault URL, `vault.default.hcp.vault.url`, encrypted with Ansible Vault. To use the playbooks with your own Vault, replace it with your own file, encrypted with your own password.
- Since v22, `tenderlink.wal` next to `secret.seed` records what the finalizer key signed, so the node never signs a height twice. v23 adds `tenderlink.aside`, the records it set aside when the slash rule in `config.toml.j2` was added. Keep the three together, and never put back an older copy of either record: the finalizer could sign a height twice. Vault holds only the seed: to move a finalizer to another host, stop the old node and copy both records too.
- Run each seed on one node only. Two finalizers with the same key vote twice.
- Without `fetch_vault_secrets=true`, nothing is fetched. A new node then creates its own seed on first start.

## Usage

```bash
ansible-galaxy collection install -r collections/requirements.yml

# a node, restoring its seed from Vault
VAULT_TOKEN=... ansible-playbook setup_node.yml --limit <host> -e fetch_vault_secrets=true --ask-vault-pass

# a config or version change on a node that already has its seed
ansible-playbook setup_node.yml --limit <host> --ask-vault-pass

# the auto-convert on the finalizer
VAULT_TOKEN=... ansible-playbook setup_autoconvert.yml --limit <host> -e fetch_vault_secrets=true --ask-vault-pass

# the auto-stake (no Vault needed); try it first with -e autostake_dry_run=true
ansible-playbook setup_autostake.yml --limit <host>
```

`setup_node.yml` shows the host, environment and node type, then pauses for 40 s and again for 20 s, so you can stop it with Ctrl-C if it's the wrong host. A changed config, binary or library restarts the node.

Logs: `/opt/zcash/log/zcash.log` for the node and `/opt/zcash-autoconvert/log/zcash-autoconvert.log` for the auto-convert.

## Monitoring

The Grafana dashboard and Prometheus alert rules for these nodes are in [encapsulate-xyz/zcash-crosslink-monitoring](https://github.com/encapsulate-xyz/zcash-crosslink-monitoring).
