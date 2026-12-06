# AGENTS.md — SigmaOS-system-adjustments

## Build & Test

```sh
bash -n sigmaos-sysctl
./sigmaos-sysctl --help
```

## Rules

- GPL-3.0-or-later license.
- No hardcoded secrets — env vars or a secret manager only.
- Fail-fast errors; secure defaults.
- Component manifest: `COMPONENT.toml`. Interconnect: `tools-sigmaos.sh`.
