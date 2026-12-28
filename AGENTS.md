# Agents Rules for dotactions/renovate-config

Shared Renovate presets, extended by other repositories. There is no release step: consumers read `main`, so a merged change reaches every repo on Renovate's next run.

## CRITICAL INSTRUCTIONS

1. **The Ponytail Workflow (Default Execution Mode)**:
    - Climb the senior dev ladder: YAGNI -> Reuse -> Stdlib -> Platform -> Deps -> Simplicity -> Minimal Diff.
    - Deletion over addition. Boring over clever.
    - Non-trivial logic must leave behind at least one runnable check (see [Testing](#testing)).

2. **Commit Policy**:
    - AI assistants are strictly prohibited from generating, suggesting, or running git commits, pushes, tags, or releases under any circumstance. Commits and releases are human-only.

3. **Plan Execution Policy**:
    - **Never** proceed to code changes or implementation commands directly from a plan unless the human developer explicitly replies with direct authorization (e.g., "go ahead", "approved", "execute").
    - A plan is strictly for review. Keep your hands off the files until permission is explicitly given.

4. **Comments & Standards**:
    - Strictly NO inline comments explaining syntax or obvious actions. Comments explain _why_ (constraints, GitHub quirks, security reasons), never _what_.
    - Ceiling of 300 lines per file (excluding `README.md`, lockfiles, fixtures and `dist/`). Always ask before performing major file splits or autonomous refactoring.

## Repository Layout

| Path | Purpose |
| :--- | :--- |
| `default.json` | What `github>dotactions/renovate-config` loads. Only lists the other presets, holds no rules |
| `base.json` | Schedule, timezone, cooldown and commit style |
| `go.json`, `npm.json`, `flutter.json`, `docker.json`, `cmake.json`, `actions.json` | Rules for one ecosystem each |
| `submodules.json` | Opt-in, deliberately not in `default.json`: it turns on a manager Renovate keeps off |
| `renovate.json` | This repo's own Renovate config, not a preset |
| `.github/workflows/internal-validate.yml` | Validates every root `*.json` and checks that the presets in `default.json` exist |
| `.github/workflows/internal-actionlint.yml`, `internal-check-refs.yml` | Thin callers of `dotactions/tooling`. They never declare `concurrency:`; the called workflow does, and an identical group deadlocks |

## Preset Rules

- JSON has no comments: explain _why_ in the rule's `description`.
- Later `packageRules` override earlier ones, and presets apply in `extends` order. The `dotactions/**` rule stays last in `actions.json`, and `/actions` stays last in `default.json`.
- Every rule sets `matchManagers` or `matchDatasources`, so it does nothing in repos without that ecosystem.
- Presets refer to each other by relative path (`/go`). That only works inside presets; `renovate.json` needs the full `github>` form.
- `rangeStrategy` goes in a rule without `matchUpdateTypes`: Renovate needs it before it knows the update type.
- A rule that only one project needs belongs in that project's `renovate.json`. Move it here once a second project needs it.
- A new ecosystem is one new file, an entry in `default.json` and a row in the `README.md` table, in the same change.

## Public API

- Preset file names are public API: renaming or removing one breaks Renovate in every repo that extends it.
- Changing the schedule, cooldown or a grouping changes behaviour in every repo. Flag it explicitly in your response.

## Pinning & Security

- Every `uses:` is pinned to a full commit SHA with a version comment: `uses: owner/repo@<40-char-sha> # vX.Y.Z`. Resolve SHAs with `git ls-remote --tags`; never guess or invent one. If you cannot resolve it, stop and ask.
- Renovate updates this repo's own pins, so there is no `dependabot.yml`. `RENOVATE_VERSION` keeps its `# renovate:` comment on the line above.
- Never interpolate `${{ }}` directly into `run:`. Pass values through `env:` and reference `"$VAR"`.
- Workflows declare `permissions: contents: read` at the top level and widen per job only where required.

## Testing

- `internal-validate.yml` checks syntax and option names, not whether a rule matches the intended packages. For a changed rule, check the effect with a dry run on a clone of a consuming repo and report which updates it proposes.
- `renovate --platform=local` ignores an uncommitted `renovate.json`; pass the config through `RENOVATE_CONFIG_FILE`.
- Local checks before finishing (run whichever apply):
    - `npx --yes --package renovate -- renovate-config-validator --strict --no-global ./*.json` (needs Node 24)
    - `docker run --rm -v "$PWD:/repo" -w /repo rhysd/actionlint:1.7.12` for workflow changes
- Report honestly which checks ran and which could not.
