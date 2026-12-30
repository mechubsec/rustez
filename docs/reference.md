# rustez reference

Detail behind the [README](../README.md). Building and testing are in [CONTRIBUTING.md](../CONTRIBUTING.md).

## Workspace

| Crate | Description | Published on |
|-------|-------------|--------------|
| `rustez` | Core library: `Device`, `Facts`, `Config` and RPC | crates.io |
| `rustez-py` | Python bindings through PyO3 | PyPI, as `rustez` |
| `rustez-cli` | Command-line tool, installed as `rustez-cli` | Not published, install from Git |

All three are built on [rustnetconf](https://github.com/mechubsec/rustnetconf), which provides the NETCONF client, SSH (through russh) and event notifications (RFC 5277).

## Command-line tool

`rustez-cli <command> --help` lists every flag.

| Command | Changes the running configuration? |
|---------|------------------------------------|
| `facts` | No |
| `rpc` | No configuration change, but it runs the command you give it |
| `config diff` | No |
| `config commit-check` | No |
| `config apply` | Yes, loads a file and commits it at once |
| `config commit` | Yes, with an optional `--confirm-minutes` timer or a `--comment` (not both) |
| `config confirm` | Keeps a change made with `--confirm-minutes` |
| `config rollback` | Yes, loads an earlier configuration and commits it |

Configuration files are read as `set` commands. Use `--format text` or `--format xml` for the other formats.

For `config rollback`, `--id` is the Junos rollback number: 0 is the active configuration and 1 is the one before it. The default is 0, so pass `--id 1` to undo the last commit.

### JSON output and exit codes

Every command accepts `--json`. It prints one JSON object, on stdout if the command worked and on stderr if it failed. The shape is the same for every command:

```json
{
  "ok": true,
  "command": "facts",
  "host": "10.0.0.1",
  "data": { "hostname": "vsrx-1", "model": "vSRX", "version": "24.4R1", "...": "..." }
}
```

On failure: `{"ok": false, "command": ..., "host": ..., "error": {"kind": "...", "message": "..."}}`.

A mistake in the flags themselves is reported as plain text, with exit code 1.

| Exit code | `error.kind` |
|-----------|--------------|
| 0 | success |
| 1 | `usage` |
| 2 | `connect` |
| 3 | `auth` |
| 4 | `rpc` |
| 5 | `load` |
| 6 | `commit` |
| 7 | `rollback` |
| 8 | `internal` |

### Passwords

The tool uses the first of these that applies:

1. `--password-file <path>`. It must be a regular file, not a symlink, with mode 0600.
2. The `RUSTEZ_PASSWORD` environment variable.
3. `--key-file <path>`, to log in with an SSH key.
4. A prompt that doesn't show what you type, if you are at a terminal.

There is no `--password` flag. A password on the command line is visible to every other process on the host through `ps`, and stays in the shell history.

## Host-key verification

If you don't choose a policy, every host key is rejected and the connection fails. That applies to the library, the Python package and the command-line tool.

| Policy | Command line | Rust | Python |
|--------|--------------|------|--------|
| Pin a fingerprint | `--host-key-fingerprint` | `HostKeyVerification::Fingerprint` | `host_key_fingerprint` |
| Use a `known_hosts` file | `--known-hosts` | `HostKeyVerification::KnownHosts` | `host_key_known_hosts` |
| Accept any key, for labs only | `--accept-any-host-key` | `HostKeyVerification::AcceptAll` | Not available |

NETCONF uses port 830, so a hashed `known_hosts` entry made for port 22 doesn't match. Connecting once with `ssh -p 830 <device>` adds the right one, after you check the fingerprint it shows. An entry with a plain, unhashed name matches on any port.

`--accept-any-host-key` turns the check off. It doesn't remember the key, so it never notices a changed one.

In Rust and Python, write the full path to your key and `known_hosts` file. `~` isn't expanded there.

To read the fingerprint, run this on the device itself:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

## Session limits

Some Junos platforms limit how many NETCONF sessions can be open at once. Going over the limit causes connection resets.

| Platform | Maximum sessions |
|----------|------------------|
| vSRX | 3 |
| SRX (branch) | 3 |
| MX / EX / QFX | 8 or more, depending on the model |

rustez doesn't enforce these limits. Keep your own connections to one device within them.

## Python platforms

PyPI has wheels for CPython 3.12 on Linux x86_64 only:

| Platform | Wheel |
|----------|-------|
| Linux x86_64 (glibc) | `manylinux` |
| Linux x86_64 (musl, such as Alpine) | `musllinux_1_2` |
| Linux aarch64, macOS, Windows | None |

For any other platform or Python version (3.10 or newer), build from source with [maturin](https://github.com/PyO3/maturin). This isn't tested on every platform. You need Rust as well.

```bash
pip install maturin
git clone https://github.com/mechubsec/rustez.git
cd rustez
maturin build --release -m rustez-py/Cargo.toml
pip install target/wheels/*.whl
```

The Python API follows PyEZ and is synchronous. `Device` and `Config` take the same names and arguments for common work, and `dev.rpc` returns `lxml` elements. The only runtime dependency is [lxml](https://pypi.org/project/lxml/) 4.9.0 or newer.

## Tested platforms

All integration tests passed on this device:

| Platform | Junos version | NETCONF | Covered |
|----------|---------------|---------|---------|
| vSRX | 24.4R1.9 | 1.0 (EOM) | Connect, facts, commands, configuration load, diff, commit and rollback, event notifications (RFC 5277) |

## Not built yet

- Typed operational data, such as interfaces, routes, ARP and LLDP
- Software management, file system, shell and SCP
- A device pool that applies the session limit for each platform
- Code generated from YANG models
- A terminal interface
- Configuration drift detection

## Compared with PyEZ

| | PyEZ | rustez |
|---|------|--------|
| Language | Python | Rust, with Python bindings |
| Concurrency | Threads | Async in Rust. The Python API is synchronous and releases the GIL while it waits on the network |
| Facts | Dictionary | Typed struct in Rust, dictionary in Python |
| NETCONF library | ncclient | rustnetconf |
| SSH library | paramiko | russh |
| Configuration templates | Jinja2 | None |
| Operational data | YAML Tables and Views | Text or XML from the device |
| Vendors | Junos only | Junos only |

## Security checks

`cargo audit` and `cargo deny` run in CI on every pull request, with no ignored advisories. Advisories that were ignored in the past, and why they no longer are, are in [.cargo/audit-ignored.md](../.cargo/audit-ignored.md). To report a vulnerability, see [SECURITY.md](../SECURITY.md).
