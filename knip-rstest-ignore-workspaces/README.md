# Knip reports an unlisted dependency in an ignored Rstest workspace

Run these commands from this directory with Node.js and pnpm
(verified with Node.js 22.23.1 and pnpm 12.15.0):

```sh
pnpm install --frozen-lockfile --ignore-scripts
pnpm run knip
```

The root Rstest config discovers `apps/ignored` through `projects`. Knip lists
that workspace in `ignoreWorkspaces`, but reports its Rstest config anyway:

```text
Unlisted dependencies (1)
@formatjs/unplugin/rsbuild  apps/ignored/rstest.config.ts:1:22
```

`apps/ignored/package.json` already declares `@formatjs/unplugin`. Expected:
Knip reports no unlisted dependency from the ignored workspace.

| Knip | Result |
| --- | --- |
| 6.44.2 | Passes |
| 6.45.0, 6.46.0, 6.47.0, 6.48.0 | Reports the error |

To compare versions without editing the manifest:

```sh
pnpm dlx knip@6.44.2 --include unlisted
pnpm dlx knip@6.45.0 --include unlisted
```
