# Arma Reforger workspace

Start with [clean setup](docs/workspace-setup.md) and the [workspace instructions](AGENTS.md). The current request selects the addon. Past projects and test scenarios stay inactive unless requested.

For armed or unarmed ground vehicles, start with [the shared port and release standard](https://github.com/mortal414/reforger-agent-harness/blob/main/docs/ground-vehicles.md). Use focused checks while iterating.

## Working on an addon

- Use the [Reforger Agent Harness](https://github.com/mortal414/reforger-agent-harness) for [workflows](https://github.com/mortal414/reforger-agent-harness/blob/main/docs/workflows.md), [feature recipes](https://github.com/mortal414/reforger-agent-harness/blob/main/docs/feature-recipes.md) and current validation tools. A new project can use the harness independently.
- Read the selected addon's own instructions and evidence. Where present, `README.local.md` lists private projects and local launchers. A clean clone deliberately omits those files.
- Use explicit projects and worlds. This branch retains older Node helpers for reproducing existing work. Check the [local playbook](docs/operations-playbook.md) for historical troubleshooting.

## History

Convoy Follower is retired. Its [overview](docs/history/retired-project/project-overview.md) and [former instructions](docs/history/retired-project/workspace-instructions.md) link to the original revision. This branch preserves historical code and records. The public project's [overview and licensing notes](https://github.com/mortal414/reforger-convoy-follower#licensing) remain on the default branch.
