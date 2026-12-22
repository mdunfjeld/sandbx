# sandbx internals

Details behind the [README](../README.md): how sandbx works and why.

## Host requirements

A krun VM needs:

- podman with the `krun` runtime (`crun-krun` on Fedora)
- crun with `krun.use_passt` support (2026-04 or later), and a libkrun whose
  `krun_add_net_unixstream` can run DHCP in the guest
- passt on the host: crun starts the host's `/usr/bin/passt` for the VM, not
  one from the image. Podman's pasta is the same package.
- `/dev/kvm` readable and writable by the user

`--runtime crun` needs only podman.

## Launch banner

Every launch prints a box with the agent, profile, runtime and port block.
`--shell` adds how to start the agent from the shell.

## `--temp`

`--temp` mounts a fresh `$TMPDIR/sandbx-<agent>-<hex>/temp` instead of a
project; the banner shows that path. It always lands at `/workspace/temp`, so
agents that key state by project path (Claude's trust prompt and history) see
one project rather than a new one per run. The directory is kept after exit:
`sandbx claude /tmp/sandbx-claude-<hex>/temp` reopens it.

## Isolation

| Guarantee | Mechanism |
| --- | --- |
| No host access beyond the project | Exactly two bind mounts: project + agent state |
| Agents can't read each other's credentials | Only the running agent's state dir is mounted |
| Sandbox is disposable, data survives | `--rm` container, bind mounts persist |
| Kernel exploit stays in guest | libkrun microVM with its own kernel (not with `--runtime crun`) |
| Host network only through reserved ports | pasta forwards specific ranges, nothing else |

## Profiles

State lives under `~/.local/share/sandbx/`, one directory per agent and
profile. Only the running agent's active profile is mounted:

```
~/.local/share/sandbx/
  profiles.json   # per agent: its profiles and which one is active
  agents/
    claude/
      default/    # mounted when claude runs with profile=default
      work/       # mounted when claude runs with profile=work
    codex/
      default/
```

`-p` only accepts a profile the agent already has, so a typo fails instead of
starting a fresh, logged-out session.

`sandbx profile create` on a name that already has state on disk takes that
state over, credentials included, and says so. Run `sandbx reset <agent> -p
<name>` to empty it.

A `profiles.json` from before per-agent profiles is migrated on first use:
each agent keeps `default`, its active profile and any profile with state on
disk, listed or not. The old file is kept as `profiles.v1.json`. Without a
`profiles.json`, an agent's state directories are its profiles.

## Ports

| Host ports | Direction | Purpose |
| --- | --- | --- |
| 30000–30009 | sandbox → host (shared), `--runtime crun` only | adb 30000, Burp proxy 30001, Burp MCP 30002, 30003–30009 free |
| 30010–30099 | host → sandbox (`127.0.0.1`) | One block of 10 per sandbox, same port inside and out |

Each sandbox claims the first free 10-port block from 30010–30099;
`$SANDBX_HOST_PORTS` holds the range inside the sandbox.

### Networking in a VM

A krun VM has a virtio-net NIC served by passt (`krun.use_passt`), not
libkrun's default TSI, which proxies every guest socket through the VMM. TSI
holds a socket's lock through a blocking `recv()`, so a program that reads on
one thread and writes on another hangs: `adb shell` froze on the first key.

A VM gets no sandbox → host ports. crun starts passt in the container's
network namespace with fixed options: `-t all` takes every free port there, so
pasta's 30000–30009 listeners could not bind (`Address already in use`), and
`--no-map-gw` leaves the guest no route to them anyway.

Inbound still works, but connections arrive at the guest's `eth0` address,
not its loopback, which is why a server in the VM must listen on `0.0.0.0`.

## Images

Per-agent images are thin layers on a shared base image, `sandbx-base`, built
from `images/Containerfile.base`. The base is Kali's fixed release
(`kali-last-release`, apt pinned to `kali-last-snapshot`) with
`kali-linux-headless`, a several-GB image.

Every image skips the build cache, so a plain rebuild pulls the latest CLI
version and a base rebuild the latest packages. `sandbx update` builds the base
only if it is missing; `--base` rebuilds it.

`--cache` reuses the base's cached layers, e.g. to resume a failed base build;
agent images never use the cache. `--cache` and `--pull` only affect the base
image. Old layers stay on disk until `podman image prune`.

### Ghidra

The base image has Kali's `ghidra` package (installed to `/usr/share/ghidra`,
with openjdk-25-jdk and the Function ID databases), set up for headless use:

- `analyzeHeadless` is on PATH (a symlink into `/usr/share/ghidra/support`).
  It runs Java scripts out of the box. Kali's Ghidra has no Jython.
- `pyghidra` runs Python scripts: `pyghidra --project-path /tmp/p ./bin
  script.py`. It is Ghidra's own bundled pyghidra wheel, installed with pipx
  against Kali's `python3-jpype`, because Ghidra bundles JPype wheels only up
  to Python 3.13 and Kali's python3 is newer. Ghidra's `pyghidraRun` is not on
  PATH: it builds its own venv and would try to compile JPype.
- `GHIDRA_INSTALL_DIR=/usr/share/ghidra` is set for pyghidra and tools built
  on it.

Heap: `analyzeHeadless` defaults to 2G, set with `GHIDRA_HEADLESS_MAXMEM`.
`pyghidra` uses Java's default, ¼ of guest RAM, and takes `-X mx6g`. The VM's
default 4 GiB is tight for large binaries, so start those with `--ram 8G` or
more.
