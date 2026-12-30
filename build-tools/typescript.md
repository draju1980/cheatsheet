# TypeScript (tsc)

[Back to Build tools](README.md)

`tsc` does two jobs: it **checks types**, and it turns TypeScript into JavaScript. Most projects use it only for the first. Vite, Bun and esbuild do the second faster, but they **do not check types**.

## Commands

| Command | Use |
|---|---|
| `npx tsc --init` | Create `tsconfig.json` |
| `npx tsc --noEmit` | Check types only. **Run it in CI** |
| `npx tsc -p tsconfig.build.json` | Build with another config |
| `npx tsc --watch --noEmit` | Check while you work |
| `npx tsc -b` | Build a project made of several parts |
| `npx tsc -b --clean` | Delete what `-b` built |
| `npx tsc --showConfig` | Final settings, after `extends` |
| `npx tsc --listFilesOnly` | Which files are included |
| `npx tsc --explainFiles` | Why each file is included |
| `npx tsc --traceResolution` | How an import was found |
| `npx tsc --extendedDiagnostics` | Where the time goes |

Install it in the project (`npm install -D typescript`), so everyone has the same version. `npx tsc` without it may download an unrelated package named `tsc`.

## tsconfig.json for a service

```json
{
  "compilerOptions": {
    "target": "es2024",
    "module": "nodenext",
    "rootDir": "src",
    "outDir": "dist",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "noEmitOnError": true,
    "isolatedModules": true,
    "skipLibCheck": true,
    "sourceMap": true,
    "types": ["node"]
  },
  "include": ["src"]
}
```

| Setting | Why |
|---|---|
| `strict` | Turns on the important checks. Without `strictNullChecks`, `null` errors reach production |
| `noUncheckedIndexedAccess` | `list[0]` may be `undefined`, and the compiler says so |
| `noEmitOnError` | **Off by default.** Without it `tsc` writes JavaScript even when there are errors |
| `isolatedModules` | Warns about code that Vite, Bun or esbuild cannot convert |
| `skipLibCheck` | Faster. Skips the types of your dependencies |
| `types` | Only these global types are loaded |

If a bundler builds the app, use `"module": "preserve"`, `"moduleResolution": "bundler"` and `"noEmit": true`.

## In CI

```bash
npm ci
npx tsc --noEmit
npx eslint .
npm test
npm run build
```

Speed: set `"incremental": true` and cache the `.tsbuildinfo` file. TypeScript 7 is a new, much faster compiler. Check that your lint and build plugins support it before you upgrade.

## Types are not security

Types are gone when the code runs. Data from outside is **not** checked.

```ts
const user = (await req.json()) as User;        // a promise, not a check
const user = UserSchema.parse(await req.json()); // checked when it runs, for example with Zod
```

| Look for in reviews | Why |
|---|---|
| `any`, `as`, `@ts-ignore` | Switches the check off. Use `unknown` and `@ts-expect-error` |
| `as` on data from requests, files, `JSON.parse` | Validate it |
| Source maps on a public site | They show your original code. Upload them to the error tracker instead |

The ESLint rules `no-explicit-any` and `no-unsafe-assignment` find these.

## Problem to fix

| Message | Fix |
|---|---|
| `TS2307: Cannot find module` | Missing package, or `moduleResolution` does not fit |
| `TS7016: Could not find a declaration file` | `npm install -D @types/NAME` |
| `TS2580: Cannot find name 'process'` | `npm install -D @types/node`, add `"types": ["node"]` |
| `TS2835: Relative import paths need explicit file extensions` | With `nodenext`, write `./file.js`, also for `file.ts` |
| Builds locally, fails in CI | Other TypeScript version, or letter case in a file name |
| Vite build is green, but types are wrong | Vite does not check. Add `tsc --noEmit` |
| Out of memory | `NODE_OPTIONS=--max-old-space-size=4096`, or split into projects with `-b` |
