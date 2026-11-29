# Known issue: package-lock.json out of sync with package.json

## Symptom

`npm ci` at the repository root fails on the archived master:

```
npm error code EUSAGE
npm error `npm ci` can only install packages when your package.json and
package-lock.json or npm-shrinkwrap.json are in sync.
npm error Missing: prettier@1.19.1 from lock file
```

## Root cause

The final release-day commit bumped `apps/editor/package.json` to 3.2.3 but the
root `package-lock.json` was not regenerated, so:

1. the lockfile still records `apps/editor` as version 3.2.2;
2. the lockfile is missing the nested optional `prettier@1.19.1` entry required
   by `@vue/component-compiler-utils`.

## Fix

Apply `package-lock-sync.patch` (in this directory) to the root
`package-lock.json`, or regenerate with `npm install` and commit the result.
The patch is the exact diff `npm install` produces, scoped to 22 changed lines.

## Verification (tested 2026-11-29, Node 18.20.4)

- Fresh clone of master, `npm ci`: fails with the EUSAGE error above.
- Same clone with the patched lockfile, `npm ci`: succeeds, 2421 packages.

## Why this is documented instead of committed

The fixed lockfile itself is ~1.9 MB, which exceeds what can be committed
through the web-based editing route available for this fork. The patch and this
note preserve the tested fix so anyone can apply it locally.
