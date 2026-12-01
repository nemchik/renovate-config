# renovate-config

A shared [Renovate](https://docs.renovatebot.com/) preset that works for any language. It sets defaults that suit most repos, and each repo adds only what is specific to it.

## Usage

Extend it from the repo's `renovate.json` (or `.github/renovate.json`):

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>nemchik/renovate-config"]
}
```

Dev dependencies are already pinned (`config:best-practices` includes `:pinDevDependencies`). JavaScript repos also decide how their runtime dependencies are pinned, because the preset doesn't choose for them:

- Apps (sites, bots, services): add `"config:js-app"`, which pins every dependency except peer dependencies.
- Libraries published for others to install: add `"config:js-lib"`, which leaves runtime dependencies as ranges.

## What it includes

| Setting | Why |
| --- | --- |
| `config:best-practices` | Renovate's recommended base. It adds the Dependency Dashboard, digest pinning for Docker images and GitHub Actions, weekly lock file maintenance, and `security:minimumReleaseAgeNpm`, which waits 3 days before proposing a new npm release. |
| `helpers:pinGitHubActionDigestsToSemver` | Pinned action digests track full versions (`v4.2.1`) instead of floating major tags (`v4`), so the version comment next to each digest is exact. |
| `customManagers:biomeVersions`, `customManagers:githubActionsVersions` | Keeps the Biome `$schema` URL and `# renovate:`-annotated version variables in workflow files up to date. Each does nothing in a repo without them. |
| `:automergeStableNonMajor`, `:automergeDigest` | Minor, patch and digest updates merge themselves when checks pass. Packages still on 0.x are excluded. |
| `:automergeLinters`, `:automergeTesters`, `:automergeTypes` | Linters, test tools and `@types/*` merge themselves when checks pass, **including major versions**. This is deliberate: these packages don't ship to users, and a major that breaks your lint config or tests fails CI and doesn't merge. If you'd rather review those majors, override this in your repo. |
| `:automergePr`, `:automergeRequireAllStatusChecks` | These are already Renovate's defaults. They're listed so the preset states its safety guarantees: every automerge goes through a PR, and every status check must pass. |
| `:enableVulnerabilityAlerts` | Opens PRs for security alerts on the platform (for example GitHub's). |
| `lockFileMaintenance.automerge` | The weekly lock file refresh from `config:best-practices` merges itself when checks pass. |
| Install-script approval managers | See below. |

### Automerge needs required status checks

On GitHub, Renovate merges through the platform's own auto-merge. If the target branch has no **required** status checks, GitHub can merge the PR before CI has run. Every repo that uses this preset should protect its default branch with the checks that matter.

## Install-script approvals

npm (11.16+, with `allowScripts` in `package.json`) and pnpm (`allowBuilds` in `pnpm-workspace.yaml`) both let you approve install scripts per package, optionally pinned to one version. In `package.json`, `esbuild@0.24.0` is pinned (only that version may run scripts) and `fsevents` is name-only (any version may):

```json
"allowScripts": {
  "esbuild@0.24.0": true,
  "fsevents": true
}
```

```yaml
# pnpm-workspace.yaml
allowBuilds:
  esbuild@0.24.0: true
  '@scope/pkg@1.2.3': true
  lefthook: true
```

Renovate doesn't update these keys itself. This preset adds two custom managers that do. When Renovate bumps `esbuild` from `0.24.0` to `0.25.0`, the `esbuild@0.24.0` key becomes `esbuild@0.25.0` **in the same PR**, so the new version can run its install script. The managers change only keys of the form `name@x.y.z: true`, including scoped names and prerelease versions. They leave name-only keys, `false` entries and union keys (`pkg@1 || 2`) alone.

### Which form to use

Pin a key to a version **only for a direct dependency whose exact version is pinned in `package.json`**. Use a name-only key for everything else:

- **Transitive dependencies** (such as `esbuild` pulled in by `vite`, or `sharp` by `next`). Their version comes from the lock file, and lock file maintenance changes it without touching the key.
- **Direct dependencies with a range** (`^1.2.3`, as `config:js-lib` leaves runtime dependencies). Renovate's own update PRs move the key along, but lock file maintenance can move the installed version within the range without touching the key.

The managers can't enforce this: they read one file at a time and can't tell whether a key belongs to a direct dependency. A pinned key for a transitive dependency still gets its own Renovate PR, which changes only the key to a version the lock file may not install, and it can automerge like any other update. If a pinned key goes stale this way, pnpm stops the install because the build isn't approved, so CI fails and the PR doesn't merge. npm 11 only warns, and the block arrives as the default in npm 12.

### Keeping a key in the same PR as its dependency

The key lands in the same branch as its dependency because both get the same default branch name (`renovate/<name>-<major>.x`). The managers set `depType` to `allowScripts` or `allowBuilds`. If your repo has `packageRules` that set `groupName` or other branch settings using `matchDepTypes` or `matchManagers`, those rules won't match the key, and the key can end up in a PR of its own. Add `allowScripts`/`allowBuilds` to `matchDepTypes` (or `regex` to `matchManagers`) in those rules, or match by `matchPackageNames` instead.
