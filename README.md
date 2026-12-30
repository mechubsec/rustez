<p align="center"><img src="docs/assets/mechub-mark.svg" width="64" alt="mechub mark"></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/core-axiom.svg">
    <img src="docs/assets/core-axiom-light.svg" width="604" alt="Core axiom: Deterministic decides. The model explains. A human approves.">
  </picture>
</p>

<h1 align="center">rustez</h1>

<p align="center">
  <a href="https://crates.io/crates/rustez"><img alt="rustez version" src="https://img.shields.io/crates/v/rustez.svg?label=rustez&color=BA3909"></a>
  <a href="https://github.com/mechubsec/rustez/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/mechubsec/rustez/actions/workflows/ci.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-393834.svg"></a>
</p>

A Rust replacement for [Juniper PyEZ](https://github.com/Juniper/py-junos-eznc). It reads facts from Junos devices, runs commands and changes configuration over NETCONF. Use it as a Rust library, a Python package or a command-line tool.

## How to install

### Manual

For the Rust library, you need Rust 1.89 or newer (from [rustup](https://rustup.rs)) and a C compiler:

```bash
cargo add rustez
cargo add tokio --features full
```

For the command-line tool, with the same requirements:

```bash
cargo install --git https://github.com/mechubsec/rustez rustez-cli
rustez-cli --version
```

For the Python package, you need Python 3.12 on Linux x86_64. On anything else, [build it from source](docs/reference.md#python-platforms).

```bash
pip install rustez
```

### With an AI agent

Paste this into your AI coding agent:

```text
Install the rustez command-line tool from https://github.com/mechubsec/rustez.
It needs Rust 1.89 or newer and a C compiler. Tell me before you install either one.
Run "cargo install --git https://github.com/mechubsec/rustez rustez-cli" and check it
with "rustez-cli --version".
Ask me for the device address, the username, the path to my SSH key and the
device's SSH host key fingerprint. Never ask me to paste a password or private key,
and don't use --accept-any-host-key.
Run "rustez-cli facts" against the device and explain the result. Don't run any
"rustez-cli config" command until I approve it.
```

## How to use

### Command line

```bash
rustez-cli facts 10.0.0.1 -u admin --key-file ~/.ssh/id_ed25519 --known-hosts ~/.ssh/known_hosts
```

Every command takes the same connection flags. They are left out below to keep the lines short:

```bash
rustez-cli rpc 10.0.0.1 "show interfaces terse"              # run a show command
rustez-cli config diff 10.0.0.1 -f change.set                # show what would change
rustez-cli config commit-check 10.0.0.1 -f change.set        # have the device check it, without committing
rustez-cli config commit 10.0.0.1 -f change.set --confirm-minutes 5   # commit, undone unless confirmed
rustez-cli config confirm 10.0.0.1                           # keep the change
rustez-cli config rollback 10.0.0.1 --id 1                   # go back to the previous commit
```

| Flag | What it does |
|------|--------------|
| `-u`, `--user <name>` | Login username. Required |
| `--key-file <path>` | Log in with an SSH private key |
| `--password-file <path>` | Read the password from a file with mode 0600 |
| `--known-hosts <path>` | Check the device's SSH host key against a `known_hosts` file |
| `--host-key-fingerprint <SHA256:...>` | Accept only this SSH host key |
| `--accept-any-host-key` | Accept any SSH host key. For labs only |
| `--json` | Print the result as JSON |

You must choose one of the three host key flags, or the connection is refused.

### Rust

```rust
use rustez::{ConfigPayload, Device, HostKeyVerification};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut dev = Device::connect("10.0.0.1")
        .username("admin")
        .key_file("/home/admin/.ssh/id_ed25519")
        .host_key_verification(HostKeyVerification::Fingerprint("SHA256:...".into()))
        .open()
        .await?;

    let facts = dev.facts().await?;
    println!("{} running Junos {}", facts.hostname, facts.version);

    let mut config = dev.config()?;
    config.lock().await?;
    config.load(ConfigPayload::Set("set system host-name new-name".into())).await?;
    if let Some(diff) = config.diff().await? {
        println!("{diff}");
        config.commit().await?;
    }
    config.unlock().await?;

    dev.close().await?;
    Ok(())
}
```

### Python

```python
from rustez import Config, Device

dev = Device(
    host="10.0.0.1",
    user="admin",
    ssh_private_key_file="/home/admin/.ssh/id_ed25519",
    host_key_fingerprint="SHA256:...",
)
dev.open()
print(dev.facts["hostname"], dev.facts["version"])

config = Config(dev)
config.lock()
config.load("set system host-name new-name", format="set")
print(config.diff())
config.commit(comment="rename device")
config.unlock()
dev.close()
```

The [reference](docs/reference.md) covers JSON output and exit codes, logging in, host keys, session limits, Python platforms, what isn't built yet and a comparison with PyEZ.

## Version history

Versions and the features added in each one are in [CHANGELOG.md](rustez/CHANGELOG.md).

---

> **Unofficial / community project.** This is an independent project. It is not affiliated with, endorsed by, sponsored by or supported by Hewlett Packard Enterprise or Juniper Networks. Product names and trademarks belong to their owners and are used only to say what this software works with. For product support and licensing, contact the vendor.

<p align="center"><sub>a mechub project · <a href="https://github.com/mechubsec">github.com/mechubsec</a></sub></p>
