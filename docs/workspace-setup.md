# Set up an Arma Reforger workspace

The [Reforger Agent Harness](https://github.com/mortal414/reforger-agent-harness) is the starting point for a new addon. It works independently of the historical Convoy Follower project. No previous scenario, workflow or release checklist is active by default.

## On a new machine

1. Follow the harness [clean setup checklist](https://github.com/mortal414/reforger-agent-harness/blob/main/docs/clean-setup.md). It covers Windows, Node.js 24+, Python 3.11+, local installation paths and the tests that work without the game.
2. Keep the harness and addon workspace side by side. If this repository is checked out as `REFORGER`, the harness instructions are at `../reforger-agent-harness/AGENTS.md`. For a new project you can start with an empty working folder and run the tools in the harness checkout. There is no need to clone old addon files.
3. Read the [workspace rules](../AGENTS.md) and the selected project's instructions. Check the harness [workflow map](https://github.com/mortal414/reforger-agent-harness/blob/main/docs/workflows.md) and [feature recipes](https://github.com/mortal414/reforger-agent-harness/blob/main/docs/feature-recipes.md). Existing jobs belong to a specific machine. Recreate bindings only for real addon-owned jobs.
4. From the harness directory, try `npm run workbench -- --help` and `npm run client:run -- --help`. Supply the full project path and the intended world. Check the dry run before executing. Use isolated profiles, an explicit addon ID and a single parent directory for each frozen package. See the [command examples](https://github.com/mortal414/reforger-agent-harness/blob/main/docs/usage.md).

## Files that stay local

An optional `README.local.md` can index private projects, evidence and launchers on this machine. Keep local observations in the project or a `docs/*.local.md` file. Neither file is required on a fresh clone. Protect a new private project with its own ignore rules or store it outside the public checkout. Check the staged file list before committing.

The public repositories contain reusable tools, working practices and historical examples. Private masters, working copies, recorded evidence, bindings and built packages require a separate local handoff. Never infer permission to upload them from a request to update the tooling.

## Reproducing a result

Record the game and Workbench versions, project revision, world, addon ID and dependency versions. Keep SHA-256 hashes of `addon.gproj`, `data.pak` and `resourceDatabase.rdb` from the same build. Save the launch arguments, full log, pre-shutdown snapshot and captures locally.

For vehicle projects, start with a [small import and TXO inspection](https://github.com/mortal414/reforger-agent-harness/blob/main/docs/asset-preparation.md#check-a-vehicle-import-in-workbench). An [offline review](https://github.com/mortal414/reforger-agent-harness/blob/main/docs/tracked-review.md) describes the original run only. Recheck the requested behavior against the new build using its actual occupants, physical movement and impact events.
