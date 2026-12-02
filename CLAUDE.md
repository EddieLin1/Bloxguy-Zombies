# Bloxguy Zombies

Boxhead-style top-down zombie shooter for Roblox, written in Luau and synced with Rojo (`default.project.json`).

## Before writing any code

Read `roblox-skills/roblox-dev-index/SKILL.md` first. It sets the project conventions and says which other `roblox-skills/*/SKILL.md` files to load for the task. Load the respective skills according to the task before you write or change any code.

If you update code, update the README.md as well.

## Layout

Source lives in `src/`, mapped into the place by `default.project.json`:

- `src/Shared` -> `ReplicatedStorage.Shared`: `Definitions/` (weapons, enemies, waves, pickups, game rules: pure data), `Types`, `Constants`, `Net` (every remote), `Util/` (Maid, Signal, Pool, Spread).
- `src/Server` -> `ServerScriptService.Server`: bootstrap Script, `Services/` (Player, Enemy, Weapon, Score, Pickup, Health, Game), `Weapons/` (GunController, firing components), `Enemies/` (Enemy class, rig, spawn locator), `Util/`.
- `src/Client` -> `StarterPlayerScripts.Client`: bootstrap LocalScript, `Controllers/` (Camera, Weapon, Crate, Spectate, UI), `UI/` (one module per HUD component), `Effects/`.
- `src/Character/Health.server.lua` -> `StarterCharacterScripts.Health`: empty override that disables Roblox's instant regen (HealthService handles delayed regen).
- `roblox-skills/` holds the development guides described above.
- `Bloxguy Zombies (Playable).rbxlx` is the place file.

## Claude worker workflow

- Work one GitHub issue at a time. Treat the issue as the complete brief: goal, scope, files in and out of scope, acceptance criteria, and checks to run.
- Use one branch per issue, named `claude/task-<issue-number>-<short-slug>`. Never push to `main`, never merge, and never force-push.
- Stay inside the issue scope. If the work needs files outside the listed scope, or the brief is ambiguous, stop and comment on the issue with the specific blocker instead of guessing.
- Make the smallest change that satisfies the issue. Follow the existing Luau/Rojo structure and the `roblox-skills` guidance loaded for the task.
- Run the exact checks listed in the issue and paste the real output in the report. If the issue lists no automated checks, say that plainly, re-read the diff for missing `--!strict`, server-authority issues, unvalidated remote input, cleanup leaks, and hard-coded tunables, and list the manual Roblox Studio checks still needed. Do not claim Studio verification unless it was actually done.
- Report on the issue with: files changed, branch and PR link, checks run and their output, skills applied, anything uncertain or skipped, and confirmation that nothing outside scope changed.
- Do not add secrets, delete files or data, or install dependencies unless the issue explicitly allows it.

## Branch workflow override

Use the single shared branch `claude/work` for every issue. Do not create per-issue branches. If `claude/work` does not exist, create it from `main`, then commit the issue changes there. Never push to `main`, never merge, and never force-push.
