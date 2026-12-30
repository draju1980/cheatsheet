# pnpm

[Back to Build tools](README.md)

Stores every package once on the disk and links it into projects. Fast, small, and strict: your code can only import what it lists in `package.json`.

## Commands

| Command | Use |
|---|---|
| `pnpm install` | Install and update the lock file |
| `pnpm install --frozen-lockfile` | Fail if the lock file is out of date. The default when `CI` is set |
| `pnpm add NAME`, `pnpm add -D NAME` | Add a package, or a dev package |
| `pnpm update NAME` | Update inside the range |
| `pnpm update --latest NAME` | Update past the range |
| `pnpm run build`, `pnpm test` | Run scripts |
| `pnpm dlx NAME` | Run a package once |
| `pnpm why NAME` | Show who needs a package |
| `pnpm outdated` | Newer versions |
| `pnpm audit --prod --audit-level high` | Known vulnerabilities in runtime packages |
| `pnpm ignored-builds` | Packages whose scripts were blocked |
| `pnpm approve-builds` | Choose which may run scripts |
| `pnpm install --prod` | Runtime packages only |
| `pnpm store prune` | Remove unused packages from the store |

## Safe defaults

Since pnpm 11, these are on without any setting:

| Protection | Does |
|---|---|
| Blocked install scripts | A package cannot run code during install until you allow it. The install **fails** and tells you |
| Release age of one day | Brand-new releases are not used. Most malicious ones are found quickly |
| No unusual sources deep in the tree | A dependency cannot bring in a Git or web address |

Make the waiting time longer in `pnpm-workspace.yaml`:

```yaml
minimumReleaseAge: 10080
minimumReleaseAgeExclude:
  - "@acme/*"
allowBuilds:
  esbuild: true
  core-js: false
overrides:
  minimist: 1.2.8
```

| Setting | Means |
|---|---|
| `minimumReleaseAge` | In **minutes**. 10080 is seven days |
| `minimumReleaseAgeExclude` | Your own packages do not have to wait |
| `allowBuilds` | `true` may run scripts, `false` stays blocked without a message |
| `overrides` | Force a version in the whole tree |

Older pnpm versions used `onlyBuiltDependencies`, and other places for these settings. Since pnpm 11, `.npmrc` is only for the registry and login:

```ini
registry=https://nexus.example.com/repository/npm-group/
@acme:registry=https://nexus.example.com/repository/npm-group/
//nexus.example.com/repository/npm-group/:_authToken=${NPM_TOKEN}
```

## Workspaces

```yaml
packages:
  - "apps/*"
  - "packages/*"
```

| Command | Use |
|---|---|
| `pnpm -r run build` | Build all, in the right order |
| `pnpm --filter @acme/api run test` | One package |
| `pnpm --filter @acme/api... run build` | It and everything it needs |
| `pnpm --filter "...[origin/main]" run test` | Only what changed, and what depends on it. **Good in CI** |
| `pnpm --filter @acme/api deploy --prod out/` | One package with its runtime packages, ready for an image |

Use `"@acme/utils": "workspace:*"` to link to a local package.

## In CI

```yaml
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
  with:
    persist-credentials: false
- run: npm install -g pnpm@12.31.0
- uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0
  with:
    node-version-file: .nvmrc
    cache: pnpm
- run: pnpm install --frozen-lockfile
- run: pnpm run build
```

pnpm must be installed before `setup-node`, or the cache step fails.

## In a container

```dockerfile
# syntax=docker/dockerfile:1
FROM node:24-slim AS build
RUN npm install -g pnpm@12.31.0
WORKDIR /app
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
RUN --mount=type=cache,id=pnpm,target=/pnpm/store \
    pnpm install --frozen-lockfile --store-dir /pnpm/store
COPY . .
RUN pnpm run build && CI=true pnpm prune --prod

FROM node:24-slim
ENV NODE_ENV=production
WORKDIR /app
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
# 1000 is the node user in this image
USER 1000
CMD ["node", "dist/server.js"]
```

## Problem to fix

| Message | Fix |
|---|---|
| `ERR_PNPM_OUTDATED_LOCKFILE` | Run `pnpm install`, commit `pnpm-lock.yaml` |
| `ERR_PNPM_IGNORED_BUILDS` | `pnpm approve-builds`, allow only what you know, commit the file |
| `ERR_PNPM_NO_MATURE_MATCHING_VERSION` | The release is too new. Wait, or exclude it if it is an urgent security fix |
| `Cannot find module` after moving from npm | Your code uses a package it never listed. Add it |
| `ERR_PNPM_PEER_DEP_ISSUES` | Fix the versions, or add a rule in `peerDependencyRules` |
| Broken links in the image | Copy the whole `node_modules`, or use `pnpm deploy` |
