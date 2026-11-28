# Consumer type-declaration fix: reproduction and test evidence

Scope: consumer-facing TypeScript declaration errors in `@toast-ui/editor@3.2.3` caused by prosemirror upstream type drift, including upstream issue #2551.

## Baseline (published npm tarball @toast-ui/editor@3.2.3)

Strict consumer harness: `tsc` (typescript@4.9), `skipLibCheck: false`, consumer importing `@toast-ui/editor`, prosemirror deps resolved fresh from declared ranges (prosemirror-model 1.25.13, prosemirror-state 1.4.4, prosemirror-commands 1.7.2):

```
types/convertor.d.ts(1,38): error TS2305: Module '"prosemirror-model"' has no exported member 'ProsemirrorNode'.
types/editor.d.ts(6,24): error TS2307: Cannot find module '@t/index' or its corresponding type declarations.
types/editor.d.ts(336,47): error TS2707: Generic type 'Plugin<PluginState>' requires between 0 and 1 type arguments.
types/spec.d.ts(4,10): error TS2459: Module '"prosemirror-commands"' declares 'Command' locally, but it is not exported.
types/spec.d.ts(40,41): error TS2707: Generic type 'Plugin<PluginState>' requires between 0 and 1 type arguments.
```

Reproduce: pack the app (`cd apps/editor && npm pack`), install the tarball into an empty project with `typescript@4.9`, copy this directory's `consumer.ts` and `tsconfig.json` next to it, run `npx tsc -p tsconfig.json`.

Note: the repo's own `test:types` runs `tsc` with `skipLibCheck: true` (root tsconfig), so it never type-checks the published `.d.ts` files; that is why these errors persisted.

## Fixes on this branch

- `convertor.d.ts`: import `Node as ProsemirrorNode` (upstream removed the `ProsemirrorNode` alias).
- `editor.d.ts`: drop redundant self-import via internal path alias `@t/index` (unresolvable for consumers; `Editor` is declared in the same file and re-exported through `index.d.ts`).
- `editor.d.ts`, `spec.d.ts`: `Plugin<any, any>` -> `Plugin<any>` (prosemirror-state 1.4+ `Plugin` takes a single optional generic; upstream issue #2551).
- `spec.d.ts`: import `Command` from `prosemirror-state`, where upstream moved it. Note: with the stricter real `Command` type, `tsc` then unmasks a latent source type error in `src/wysiwyg/marks/link.ts`.
- `src/wysiwyg/marks/link.ts`: pass `[mark]` (Mark array) to `createTextNode`, matching its declared parameter type. Behavior-neutral at runtime: `createTextNode` delegates to prosemirror `Schema.text`, whose `MarkSet.from` accepts a single Mark or an array; existing addLink-with-linkText tests (wwCommand.spec.ts:524-579) exercise this exact path and pass before and after.

## Results on this combined branch

- Strict consumer harness: 0 errors (was 4 distinct errors / 5 lines at baseline).
- Repo `tsc`: clean.
- Jest: 47 suites, 1458 tests, 24 snapshots, all passing (Node 18; build `libs/toastmark` and `apps/editor` before running).
- Browser interaction proof: self-contained `dist/cdn/toastui-editor-all.min.js` built with the fix, loaded in real Chrome; toolbar Insert link -> URL `https://example.com/foo` -> link text `foo` -> OK produced `<p><a href="https://example.com/foo">foo</a></p>`.

## Evidence limits

- Unit/integration tests and one scripted browser interaction; no manual QA.
- Consumer harness tested with typescript@4.9 and freshly resolved prosemirror versions; consumers pinned to prosemirror-state < 1.4 would not have `Command` exported from `prosemirror-state` (they are also unaffected by the original #2551 breakage, which 1.4 introduced).
