# Contributing to Prism

Thanks for helping. Bug reports, accessibility findings, fixes and new components are all welcome. For anything large, open an issue first so we can agree the shape.

## Setup

CI uses Node 22, and `package.json` pins pnpm 9.

```sh
pnpm install
pnpm dev
```

## What belongs here

Prism is a usable collection. Experiments that move the target, chase the cursor or loop forever belong in [chaos-components](https://github.com/Sammii-HK/chaos-components).

A component should:

- live in one file in `app/lib/components/`, with a named export and a props interface (shared hooks and primitives are fine)
- work by keyboard, with correct roles and names
- respect `prefers-reduced-motion`
- animate with springs or `requestAnimationFrame`, not an animation library
- use Lucide for interface icons (`pnpm lint:icons` checks this)
- stay usable if the colour is taken away
- describe its limits honestly, including anything not yet tested

## Adding a component

1. Write `app/lib/components/<slug>.tsx`.
2. Write `app/demos/<slug>.tsx` with a default export.
3. Export it from `app/lib/components/index.ts`.
4. Add an entry to `app/lib/registry.ts`.
5. Add the dynamic import to the component map in `app/[slug]/page.tsx`.
6. To make it installable with shadcn, add it to `registry.config.json` and run `pnpm registry:build`.

If you change the source of an installable component, or a hook or primitive it uses, run `pnpm registry:build` and commit the updated files in `public/r/`.

## Before opening a pull request

```sh
pnpm lint
npx tsc --noEmit
pnpm test
pnpm build
```

CI runs lint, the type check and the build. It does not run the tests, so please run `pnpm test` yourself. If you touched overlays, the AI response or expressions, also run the browser specs:

```sh
pnpm exec playwright test
```

Say what you checked by hand, and include a short recording for visual or motion changes.

## Licence

By contributing you agree that your work is released under the [MIT licence](./LICENSE).
