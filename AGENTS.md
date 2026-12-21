# Arma Reforger addon workspace

The user's current request selects the project. Start with [the workspace index](README.md) and the selected addon's own instructions and evidence. No past project, goal, scenario, test matrix or release gate is active by default. Never infer authorization to resume old tasks from archived instructions, checklists, goals or dated run reports. Leave unrelated changes, active sessions and historical work intact.

## Boundaries

- Keep models, private source, recordings, reference sheets, local configurations, generated packs and private bindings on this machine. Never publish, push or share without explicit approval. Work on a copy of approved source and check its hash. Keep delivery folders untouched.
- Keep vehicle assets, scripts, worlds and game-specific probes in their project. Maintain general tools, tests and operating lessons in the [separate harness](https://github.com/mortal414/reforger-agent-harness/blob/main/AGENTS.md). Read the adjacent `../reforger-agent-harness/AGENTS.md` when installed. See [setup](docs/workspace-setup.md) for a new machine. Check the harness workflows, bindings and feature recipes before designing new systems. Use its explicit project, world and measurement contracts. Respect reservations and player-owned sessions.
- Review working tree status before and after edits. Never restore deleted projects, clean caches or reset unrelated changes as part of routine development.

## Local development

- Use explicit project paths, addon IDs and worlds. Workbench validates and packs with `npm run workbench -- validate` or `pack` plus the project, destination where applicable and `--execute`. An editor launch must select the project and world explicitly. Authorize scripts only for trusted local projects.
- No changes to addon source, worlds or resource databases while source Workbench or F5 is open. Parallel source edits during standalone gameplay require a separate, immutable pack. Verify and record the SHA-256 of addon.gproj, data.pak and resourceDatabase.rdb from the same build. Use a unique GUID folder under a dedicated addon parent. Never load duplicate GUIDs.
- Use `npm run client:run` with an isolated profile, explicit addon, parent and world. The helper sets the executable working directory. Use `--keep-open` for player sessions and a bounded duration for tests. Never stop a player session for testing. Keep private servers loopback-only and verify actual bindings.
- Start small. Use a controlled scene, state measurements, bounded outcomes and real captures. GAME indicates startup. Verify physical results separately, including direction and powered contact for driving, original occupants for crew actions and actual impact for firing. Distinguish simulated controls from player input and never infer multiplayer results from single player.
- Preserve complete logs, terminal snapshots, package identity, observed results and separate shutdown errors. Record new UI observations in the project log or shared playbook. Reacquire the intended window after transitions. Observe before and after one action and stop on uncertain input. Use [the local playbook](docs/operations-playbook.md) for historical troubleshooting as needed.
