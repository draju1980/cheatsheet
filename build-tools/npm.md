# npm (Node.js)

[Back to Build tools](README.md)

## Daily commands

| Command | Use |
|---|---|
| `npm ci` | Install exactly what the lock file says. **Use this in CI** |
| `npm install` | Install and update the lock file. Use it on your machine |
| `npm install PACKAGE` | Add a runtime dependency |
| `npm install -D PACKAGE` | Add a dev dependency |
| `npm ci --omit=dev` | Install runtime dependencies only |
| `npm run build` | Run the `build` script from `package.json` |
| `npm test` | Run the `test` script |
| `npm ls PACKAGE` | Show who uses a package, and which versions |
| `npm explain PACKAGE` | Show why a package is installed |
| `npm outdated` | List newer versions |
| `npm audit --omit=dev --audit-level=high` | Fail on high or critical problems in runtime packages |
| `npm pack --dry-run` | List what would be published |
| `npm cache verify` | Check the local cache |

| | `npm install` | `npm ci` |
|---|---|---|
| Reads | `package.json`, then the lock file | the lock file only |
| Changes the lock file | yes, if it must | never |
| Manifest and lock file disagree | updates the lock file | **fails** |
| `node_modules/` | updates it | deletes it first |

Yarn and pnpm use `yarn install --immutable` (Yarn 1: `--frozen-lockfile`) and `pnpm install --frozen-lockfile`.

## Same Node version everywhere

```bash
echo 24 > .nvmrc
nvm install && nvm use
```

```json
{
  "engines": { "node": ">=24 <25" }
}
```

`engines` is only a warning unless `.npmrc` has `engine-strict=true`. Use a supported LTS version. Node 20 and older no longer get security fixes.

## Registry and tokens: .npmrc

```ini
registry=https://nexus.example.com/repository/npm-group/
@acme:registry=https://nexus.example.com/repository/npm-group/
//nexus.example.com/repository/npm-group/:_authToken=${NPM_TOKEN}
engine-strict=true
ignore-scripts=true
```

- Commit this file. `${NPM_TOKEN}` is read from the environment, so no secret is stored.
- To publish, set `publishConfig.registry` in `package.json` to the **hosted** repository. A group is read only.
- Give internal packages a scope such as `@acme/`. It stops someone from publishing the same name on the public registry. See [dependency confusion](../cicd/nexus.md#dependency-confusion).

## Install scripts are a risk

A package can run its own code during install. Malware uses this to read tokens from CI.

| Do | How |
|---|---|
| Turn scripts off | `npm ci --ignore-scripts`, or `ignore-scripts=true` in `.npmrc` |
| Run the few you need | `npm rebuild PACKAGE` after the install |
| Check signatures | `npm audit signatures` |
| Wait before you take a new release | Set a minimum age in Dependabot or Renovate. Bad releases are usually found within days |
| Give the install step no secrets | Set deploy tokens on the deploy step only |

`ignore-scripts=true` also skips your own `pre` and `post` scripts, such as `prebuild`. `npm run build` itself still runs.

## Runbook: dependency conflict

Sign: `ERESOLVE unable to resolve dependency tree`, or two copies of a library such as React.

1. `npm ls PACKAGE` shows every version and who asked for it.
2. Upgrade the parent package that wants the old version. This is the best fix.
3. If there is no new parent, force the version in `package.json`, then run `npm install`:

   ```json
   {
     "overrides": {
       "minimist": "1.2.8"
     }
   }
   ```

4. Run the tests. You are using a combination the author did not test.

Avoid `--force` and `--legacy-peer-deps` in CI. They hide the conflict.

## Problem to fix

| Message | Cause | Fix |
|---|---|---|
| `npm ci can only install packages when your package.json and package-lock.json are in sync` | Someone edited the manifest by hand | Run `npm install`, commit the lock file |
| `Cannot find module 'X'` in production only | X is a dev dependency | Move it: `npm install --save-prod X` |
| `Cannot find module './File'` on Linux only | Letter case | Rename the file to match the import |
| `EBADENGINE` | Wrong Node version | `nvm use` |
| `EINTEGRITY` | The file differs from the hash in the lock file | **Stop.** Find out why it changed before you regenerate the lock file |
| `E401`, `E403` | Token missing, expired, or lacks permission | Check `NPM_TOKEN` is set in that step |
| `JavaScript heap out of memory` | Build needs more memory | `NODE_OPTIONS=--max-old-space-size=4096` |
| `gyp ERR!` | A native module has no ready-made binary | Use an image with `python3`, `make` and `g++` in the build stage |
