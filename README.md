# sandbx

Run AI coding agents in disposable sandboxes. Each agent runs in its own small
virtual machine and can only see your project and its own login, nothing else
on your computer.

Supported agents: `claude`, `codex`, `copilot`, `opencode`, `vibe`, `agy`
(Google Antigravity CLI).

## Quick start

```sh
./install.sh              # install the sandbx command
sandbx update             # build the images (first time only)
sandbx claude ~/project   # start Claude in ~/project
```

The sandbox is deleted when the agent exits, but logins and session history
are kept, so you stay logged in between runs. You can run several sandboxes at
once.

## Requirements

- podman with krun support (`sudo dnf install crun-krun` on Fedora)
- passt
- access to `/dev/kvm`

No KVM? `--runtime crun` uses a plain container instead and needs only podman.
See [docs/internals.md](docs/internals.md#host-requirements) for the exact
crun and libkrun versions needed.

## Usage

```
sandbx <agent> [path]              start the agent in path (default: current directory)
sandbx <agent> [path] -- ARGS      pass ARGS to the agent
sandbx <agent> --shell             open a shell in the sandbox instead
sandbx <agent> --temp              use a new temporary directory instead of a project
sandbx <agent> -p work             use the "work" profile
sandbx <agent> --ram 8G --cpus 4   give the VM more memory or CPUs
sandbx <agent> --runtime crun      use a plain container instead of a VM
sandbx <agent> --no-relabel        skip SELinux relabeling of the project
sandbx <agent> --dry-run           show the podman command without running it

sandbx list                        show agents, images and profiles
sandbx update                      update the agents (see Updating)
sandbx reset <agent>               delete the agent's login and history
```

### Signing in to agy

agy's usual sign-in waits for your browser to call back into the sandbox,
which it can't reach. Sign in with a code instead:

```sh
sandbx agy -- login --no-browser
```

Open the URL it prints, sign in, and paste the code back. The login is kept
like any other agent's.

## Profiles

Profiles keep separate logins for the same agent, such as personal and work
accounts. Every agent starts with a `default` profile, and each agent has its
own profiles.

```sh
sandbx profile create claude work      # add a profile
sandbx profile set claude work         # use it by default
sandbx claude -p default ~/project     # or pick one for a single run
sandbx profile list                    # see them all
sandbx profile rename claude work job
sandbx profile delete claude job
```

## What is isolated

- The agent sees only the project directory and its own login.
- Agents can't read each other's logins.
- Each VM has its own kernel, so a kernel exploit stays inside it
  (not with `--runtime crun`).
- The agent can't reach services on your computer, except a few reserved ports.

The agent can still reach the internet and your local network. Check what it
leaves in your project (git hooks, `.envrc`, task files) before running
anything from it outside the sandbox.

## Ports

Each sandbox gets its own block of 10 ports between 30010 and 30099, shown
when it starts. A server on one of those ports is reachable from your computer
at `127.0.0.1` on the same port. Inside a VM, the server must listen on
`0.0.0.0`.

With `--runtime crun`, the sandbox can also reach these ports on your
computer:

| Port | Use |
| --- | --- |
| 30000 | adb server |
| 30001 | Burp proxy |
| 30002 | Burp MCP |
| 30003–30009 | free |

To share your adb server, start it on port 30000:

```sh
adb kill-server; ANDROID_ADB_SERVER_PORT=30000 adb start-server
```

## Updating

```sh
sandbx update claude          # update one agent
sandbx update                 # update all agents
sandbx update --base --pull   # also rebuild the base image with the latest packages
```

The base image is Kali Linux with its standard tools and headless Ghidra
(`analyzeHeadless`, `pyghidra`), so it takes a while to build and uses several
GB. `podman image prune` frees the space used by old
images.

## Install / uninstall

```sh
./install.sh                            # install into ~/.local/bin
./install.sh --prefix /usr/local/bin    # or somewhere else
./uninstall.sh                          # uninstall
./uninstall.sh --purge --images         # also delete logins, history and images
```

Run `./install.sh` again if you move the repo.

For how sandbx works under the hood, see [docs/internals.md](docs/internals.md).

## License

MIT; see [LICENSE](LICENSE).
