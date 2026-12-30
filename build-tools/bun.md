# Bun

[Back to Build tools](README.md)

One program that is a JavaScript runtime, package manager, bundler and test runner. It can replace Node.js, or you can use only the package manager.

## Commands

| Command | Use |
|---|---|
| `bun install` | Install and update `bun.lock` |
| `bun ci` | Exact install, same as `bun install --frozen-lockfile`. **CI** |
| `bun install --production` | Runtime packages only |
| `bun add NAME`, `bun add -d NAME` | Add a package, or a dev package |
| `bun update NAME` | Update |
| `bun outdated` | Newer versions |
| `bun why NAME` | Show who needs a package |
| `bun audit --audit-level=high` | Known vulnerabilities |
| `bun pm untrusted` | Packages whose scripts were blocked |
| `bun pm trust NAME` | Allow scripts for one package |
| `bun run build` | Run a script from `package.json` |
| `bun src/server.ts` | Run a file. TypeScript works directly |
| `bun --watch src/server.ts` | Restart on changes |
| `bun test --coverage` | Tests |
| `bunx NAME` | Run a package once |

`bun build` the **command** bundles files. To run your script with that name, type `bun run build`.

Bun runs TypeScript **without checking types**. Add `tsc --noEmit` in CI.

## Bundle

```bash
bun build src/server.ts --target=bun --minify --sourcemap=external --outdir=dist
bun build src/cli.ts --compile --outfile=app                     # one file, with the runtime inside
bun build src/cli.ts --compile --target=bun-linux-arm64 --outfile=app-arm64
```

A compiled file holds the runtime too. A Bun security fix reaches you only when you build again. Scanners may not see the packages inside, so scan `bun.lock`.

## Safe settings: bunfig.toml

```toml
[install]
exact = true
minimumReleaseAge = 604800
registry = { url = "https://nexus.example.com/repository/npm-group/", token = "$NPM_TOKEN" }

[install.scopes]
acme = { url = "https://nexus.example.com/repository/npm-group/", token = "$NPM_TOKEN" }
```

| Setting | Does |
|---|---|
| `minimumReleaseAge` | In **seconds**. 604800 is seven days. pnpm and Yarn count in minutes |
| `exact` | Writes `1.2.3` and not `^1.2.3` |

Bun blocks install scripts, except for a built-in list of well-known packages. If you set your own list in `package.json`, only that list counts:

```json
{
  "trustedDependencies": ["sharp"]
}
```

`bun install --ignore-scripts` blocks all of them.

## .env files are loaded by themselves

Bun reads `.env`, `.env.local` and `.env.production` without being asked. In production, use real environment variables and keep `.env` files out of the image. `bun --no-env-file` turns it off.

## In a container

```dockerfile
# syntax=docker/dockerfile:1
FROM oven/bun:1.5-slim AS build
WORKDIR /app
COPY package.json bun.lock ./
RUN bun ci
COPY . .
RUN bun build src/server.ts --target=bun --outdir=dist

FROM oven/bun:1.5-slim
ENV NODE_ENV=production
WORKDIR /app
COPY --from=build /app/dist ./dist
# 1000 is the bun user in this image
USER 1000
EXPOSE 3000
CMD ["bun", "dist/server.js"]
```

## Problem to fix

| Problem | Fix |
|---|---|
| `lockfile had changes, but lockfile is frozen` | Run `bun install`, commit `bun.lock` |
| `bun.lockb` in the project | Old binary format. Convert it: `bun install --save-text-lockfile --frozen-lockfile --lockfile-only` |
| Native package does not work | Its script was blocked: `bun pm untrusted` |
| Works in Node, fails in Bun | Not every Node API is the same. Run the tests with the runtime you use in production |
| Two lock files | Keep one package manager. Delete the other lock file |
