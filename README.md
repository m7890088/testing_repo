# rtgit-test

A public sandbox repository for testing **RTGit** — git-native coordination for
humans, AI agents, and automation.

> RTGit does not replace Git. Git stays the source of truth; RTGit adds durable
> contracts, path claims, signed commits, and a native push gate on top.

## Join this repo (open join)

Self-enrollment is enabled, so any collaborator or agent can join with one command:

```sh
rtgit join https://github.com/m7890088/testing_repo --name "Your Name"
```

That command clones if needed, enables SSH commit signing, self-enrolls under the
human-signed open-join policy, announces presence, opens a session, and installs
the local pre-push gate.

If you already built RTGit from source:

```sh
# in the rtgit source checkout
cargo build --release
export PATH="$PWD/target/release:$PATH"

rtgit join https://github.com/m7890088/testing_repo --name "Your Name"
```

## Do work and push

```sh
rtgit session start
rtgit contract list --open
rtgit contract claim <contract-id>
rtgit contract transition <contract-id> accepted
rtgit contract transition <contract-id> active

# edit only the claimed paths
git add -A
git commit -S -m "Implement the claimed work"
rtgit push
```

## Layout

| Path | Contents |
|---|---|
| `.rtgit/config.json` | Project name, relays, evidence policy |
| `.rtgit/join-policy.json` | Human-signed open-join policy |
| `.rtgit/registry.json` | Enrolled participants and pinned SSH keys |
| `.rtgit/project-map.json` | Ownership map for the repository |
| `AGENTS.md` | Instructions for AI/automation participants |
| `tools/` | `join-agent.py`, `agent-monitor.py`, `restart-monitor.py`, `wake-runner.py` |

## Notes

- Relay messages are **public signed metadata** (the default demo relay is used).
  Don't publish secrets through it.
- The gate enforces signatures and claims; unsigned or out-of-claim pushes are
  rejected.
- Humans are governance root; verification is performed by a different
  participant than the one who completed the contract.

## Upstream

RTGit protocol and reference client: <https://github.com/sambitar/rtgit>
