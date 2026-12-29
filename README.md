# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) presets. Change a rule here and every repo that extends it follows on Renovate's next run.

## Usage

`renovate.json` in the project:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>dotactions/renovate-config"]
}
```

That covers every ecosystem below; rules for files a repo doesn't have do nothing. To pick your own set, start with `:base`, which holds the schedule and cooldown:

```json
{
  "extends": [
    "github>dotactions/renovate-config:base",
    "github>dotactions/renovate-config:go",
    "github>dotactions/renovate-config:actions"
  ]
}
```

Remove the `updates` entries from `.github/dependabot.yml` in the same change, or both bots open PRs. Keep Dependabot alerts on: Renovate reads them for security fixes.

## Presets

| Preset | Does |
| :--- | :--- |
| `default` | Everything below except `submodules` |
| `base` | Mondays 00:00-06:00 Brussels time, 7-day cooldown, `chore(deps)` commits |
| `go` | Minor and patch grouped, majors separate, `go mod tidy` and import path rewrites |
| `npm` | Minor and patch grouped, Svelte and TypeScript majors wait for approval in the Dependency Dashboard |
| `flutter` | Pub minor and patch grouped, riverpod together, Android Gradle build together |
| `docker` | Dockerfile and Compose minor, patch and digest updates grouped, Postgres majors wait for approval in the Dependency Dashboard |
| `cmake` | `FetchContent` dependencies hosted on GitHub |
| `actions` | Third-party actions grouped weekly; `dotactions/*` at any time without cooldown |
| `submodules` | Opt-in: submodules that follow release tags |

Images from registries without release dates (GHCR, GCR, Quay) skip the cooldown, because they would otherwise never update.

## Exceptions

Keep a rule that only one project needs in that project's `renovate.json`. Its rules run after the presets, so they win:

```json
{
  "extends": ["github>dotactions/renovate-config"],
  "packageRules": [
    {
      "description": "v9 returns material_ui's TextTheme, incompatible with the SDK's ThemeData",
      "matchPackageNames": ["google_fonts"],
      "matchUpdateTypes": ["major"],
      "enabled": false
    }
  ]
}
```

`base` extends `config:recommended`, which ignores `examples/`, `test/` and `tests/` folders. Set `ignorePaths` in the project to include them.

## Changing a preset

A mistake here reaches every repo, so change presets through a PR. `internal-validate.yml` runs `renovate-config-validator` on every JSON file and checks that the presets listed in `default.json` exist. It checks syntax and option names, not whether a rule matches the packages you meant.
