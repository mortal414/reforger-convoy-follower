# Reforger Convoy Follower

An unfinished convoy-following experiment for Arma Reforger, with addon source, test scenes, radio assets, and local test tools.

**Retired. No Workshop release.** Repeatable one-, two-, and three-truck driving tests remain incomplete.

## Starting a new addon

Use the [clean workspace setup](docs/workspace-setup.md) and [workspace instructions](AGENTS.md). The independent [Reforger Agent Harness](https://github.com/mortal414/reforger-agent-harness) contains the current workflows, tests and vehicle review tools. The [workspace branch](https://github.com/mortal414/reforger-convoy-follower/tree/codex/release-hardening) retains additional historical work.

## Contents

- [Convoy Follower addon](addons/ConvoyFollower/README.md)
- [Map-maker setup](docs/convoy-mapmaker-quickstart.md)
- [Test scenarios and remaining checks](docs/convoy-automated-smoke.md)
- [Everon demo](docs/convoy-everon-demo.md)
- [Voice assets and provenance](docs/convoy-generated-voice.md)

## Reproducing the historical project

Requires Node.js 24+ and Windows with Arma Reforger Tools.

1. Copy `reforger-agent.config.example.json` to `reforger-agent.config.json` and set local paths.
2. Run `npm ci`.
3. Run `npm run typecheck && npm test && npm run build`.

The [original handoff](docs/harness-handoff.md), [command notes](docs/local-harness.md) and [operations playbook](docs/operations-playbook.md) describe past experiments. Launchers dry-run unless `--execute` is supplied.

CI covers the TypeScript tools, not Enfusion validation or convoy driving.

## Licensing

No project-wide reuse license has been selected. Public source is not a general redistribution license. Voice dependencies have separate terms documented in the [voice notes](docs/convoy-generated-voice.md).
