# Yarn

[Back to Build tools](README.md)

There are two very different tools with this name. Check first: `yarn --version`.

| | Yarn 1 (Classic) | Yarn 2 and later (Berry) |
|---|---|---|
| State | Frozen, old projects only | Current |
| Settings | `.npmrc`, `.yarnrc` | `.yarnrc.yml` |
| Exact install | `yarn install --frozen-lockfile` | `yarn install --immutable` |
| Install scripts of packages | Run | **Off by default** in current releases |
| Folder | `node_modules/` | Plug'n'Play (`.pnp.cjs`), or `node_modules/` if you choose |

## Commands (Yarn 4)

| Command | Use |
|---|---|
| `yarn install` | Install and update the lock file |
| `yarn install --immutable` | Fail if the lock file would change. **CI** |
| `yarn add NAME`, `yarn add -D NAME` | Add a package, or a dev package |
| `yarn up NAME` | Update everywhere in the project |
| `yarn remove NAME` | Remove |
| `yarn run build` | Run a script |
| `yarn dlx NAME` | Run a package once, without installing it |
| `yarn why NAME -R` | Show who needs a package |
| `yarn dedupe --check` | Fail if there are copies that could be merged |
| `yarn npm audit --all --recursive --severity high` | Known vulnerabilities, whole tree |
| `yarn workspaces focus --all --production` | Runtime packages only, for the image |
| `yarn workspaces foreach -At run build` | Build all workspaces, in order |

## Use one version for everybody

`package.json`:

```json
{
  "packageManager": "yarn@4.19.0"
}
```

```bash
npm install -g corepack     # newer Node versions no longer include it
corepack enable
```

Corepack then uses this version. The other way is `yarn set version 4.19.0`, which can store Yarn in `.yarn/releases/`. That file is a program: review changes to it.

## Safe settings: .yarnrc.yml

```yaml
nodeLinker: node-modules
enableScripts: false
npmMinimalAgeGate: 10080
enableHardenedMode: true
npmRegistryServer: "https://nexus.example.com/repository/npm-group/"
npmScopes:
  acme:
    npmRegistryServer: "https://nexus.example.com/repository/npm-group/"
    npmAuthToken: "${NPM_TOKEN:-}"
```

| Setting | Does |
|---|---|
| `enableScripts: false` | No install scripts. Current versions have this as default. Say it anyway |
| `npmMinimalAgeGate` | Minutes a release must be old. 10080 is seven days. The default is one day |
| `enableHardenedMode` | Checks that the lock file matches the registry. Stops a changed lock file in a pull request from a stranger. Slower, so use it on pull requests |
| `nodeLinker: node-modules` | The normal folder, if a tool does not work with Plug'n'Play |

Allow scripts for one package, in the main `package.json`:

```json
{
  "dependenciesMeta": {
    "sharp": { "built": true }
  }
}
```

Force a version in the whole tree with `resolutions`:

```json
{
  "resolutions": {
    "minimist": "1.2.8"
  }
}
```

## What goes in Git

Commit `yarn.lock`, `.yarnrc.yml`, `.yarn/patches`, `.yarn/releases`. Leave out `.yarn/cache` and `.pnp.*`, unless you choose to store all packages in Git.

## Move from Yarn 1

```bash
yarn set version stable
yarn install            # converts yarn.lock
```

Then replace `--frozen-lockfile` with `--immutable` in CI, move the registry settings to `.yarnrc.yml`, and allow the few packages that need scripts.

## Problem to fix

| Message | Fix |
|---|---|
| `YN0028: The lockfile would have been modified` | Run `yarn install`, commit `yarn.lock` |
| `YN0004: ... lists build scripts, but all build scripts have been disabled` | Expected. Allow it only if the package needs it |
| `YN0018: ... The remote archive doesn't match the expected checksum` | **Stop.** Find out why the file changed |
| `This project's package.json defines "packageManager"` | Enable Corepack |
| A tool cannot find modules | Set `nodeLinker: node-modules` |
| `YN0041: Invalid authentication` | `NPM_TOKEN` is not set, or in the wrong scope |
