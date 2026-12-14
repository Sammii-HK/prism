# Prism

<p align="center">
  <a href="https://prism.sammii.dev"><img src="./docs/media/hero.gif" alt="Prism home page: toggling switches, dragging a slider and choosing from a select while the colour follows the pointer" width="100%" /></a>
</p>

<p align="center"><strong>Hand-built React components that answer to you: spring physics, position-mapped colour, and source you can copy and own.</strong></p>

<p align="center">
  <a href="https://prism.sammii.dev">Live demo</a> ·
  <a href="https://prism.sammii.dev/components">Components</a> ·
  <a href="https://prism.sammii.dev/docs/installation">Installation</a> ·
  <a href="./docs/media/tour.mp4">Video tour (MP4)</a>
</p>

<p align="center">
  <a href="https://github.com/Sammii-HK/prism/actions/workflows/ci.yml"><img src="https://github.com/Sammii-HK/prism/actions/workflows/ci.yml/badge.svg" alt="CI status" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/licence-MIT-blue?style=flat-square" alt="MIT licence" /></a>
</p>

---

## Gallery

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://prism.sammii.dev/ai-response"><img src="./docs/media/ai-response.gif" alt="AI response showing tool call steps and then streaming an answer" width="100%" /></a>
      <br /><strong><a href="https://prism.sammii.dev/ai-response">AI response</a></strong><br />Thinking, tool calls, streamed text and citations, replayed from recorded runs.
    </td>
    <td width="50%" valign="top">
      <a href="https://prism.sammii.dev/spring-field"><img src="./docs/media/spring-field.gif" alt="A grid of dots, each on a spring, parting around the pointer and settling back" width="100%" /></a>
      <br /><strong><a href="https://prism.sammii.dev/spring-field">Spring field</a></strong><br />A grid of springs with stiffness and damping you can tune.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://prism.sammii.dev/sheet"><img src="./docs/media/sheet.gif" alt="Bottom sheet opening, being dragged and flicked closed, then a settings sheet" width="100%" /></a>
      <br /><strong><a href="https://prism.sammii.dev/sheet">Sheet</a></strong><br />Drag it, let go, and the spring picks up from where you left it.
    </td>
    <td width="50%" valign="top">
      <a href="https://prism.sammii.dev/toast"><img src="./docs/media/toast.gif" alt="Toasts stacking in the corner and fanning out on hover" width="100%" /></a>
      <br /><strong><a href="https://prism.sammii.dev/toast">Toast</a></strong><br />A stack that fans out and pauses its timers on hover.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://prism.sammii.dev/floating-dock"><img src="./docs/media/floating-dock.gif" alt="Floating dock icons lifting and glowing under the pointer" width="100%" /></a>
      <br /><strong><a href="https://prism.sammii.dev/floating-dock">Floating dock</a></strong><br />Only the icon you point at lifts, and nothing slides out from under you.
    </td>
    <td width="50%" valign="top">
      <a href="https://prism.sammii.dev/morph-tabs"><img src="./docs/media/morph-tabs.gif" alt="Tab indicator springing between four tabs" width="100%" /></a>
      <br /><strong><a href="https://prism.sammii.dev/morph-tabs">Morph tabs</a></strong><br />The active pill morphs its position and width.
    </td>
  </tr>
</table>

### Applied showcases

Three working tools built from the components.

<table>
  <tr>
    <td width="33%" valign="top"><a href="https://prism.sammii.dev/showcase/darkroom"><img src="./docs/media/darkroom.gif" alt="Grading a black and white photograph and switching toning presets" width="100%" /></a><br /><strong>Darkroom</strong><br />Grade a photograph: curves, tone and export.</td>
    <td width="33%" valign="top"><a href="https://prism.sammii.dev/showcase/console"><img src="./docs/media/console.gif" alt="Deploying a build and watching the logs stream" width="100%" /></a><br /><strong>Release console</strong><br />Simulated deploys, live logs and flags.</td>
    <td width="33%" valign="top"><a href="https://prism.sammii.dev/showcase/synth"><img src="./docs/media/synth.gif" alt="Playing the synth keys and sweeping the filter pad" width="100%" /></a><br /><strong>Synth</strong><br />An eight-voice polysynth for mouse, touch or keys.</td>
  </tr>
</table>

### One behaviour, three design languages

<a href="https://prism.sammii.dev/expressions"><img src="./docs/media/expressions.gif" alt="The same settings form switching between the Luminous, Reserved and Editorial expressions" width="100%" /></a>

## Features

- **31 components and 4 interaction studies**, each with its own demo route.
- **Hand-written motion.** Springs and `requestAnimationFrame` loops, with no animation library.
- **Position-mapped colour.** Shared gradient functions turn pointer position into colour.
- **Light on dependencies.** No animation or UI kit. Components use React, and some use [Lucide](https://lucide.dev) icons.
- **Accessibility is part of the design.** Component pages describe keyboard and reduced motion behaviour, and Playwright specs cover the overlays, AI response and expressions.
- **[Expressions](https://prism.sammii.dev/expressions).** One set of props and one behaviour contract, drawn three ways: Luminous, Reserved and Editorial.
- **X-ray mode.** Press <kbd>Alt</kbd>/<kbd>Option</kbd> + <kbd>X</kbd> on the site to inspect spring traces, hit targets, focus order, roles and contrast.
- **[Interaction lab](https://prism.sammii.dev/lab).** Experiments that show their own evidence, measured in your browser.

## Quick start

### Use a component in your project

Eight components install as editable source through the [shadcn CLI](https://ui.shadcn.com/docs/cli). You need React 18+ and Tailwind CSS 4, and the current styles expect a dark surface.

```sh
npx shadcn@latest init   # skip if you already have components.json
npx shadcn@latest add https://prism.sammii.dev/r/prism-async-button.json
```

Swap `async-button` for any of: `ai-response`, `dialog`, `sheet`, `popover`, `tooltip`, `toast`, `menu`. Files land under your UI directory in `prism/`; keep that folder together, as they use relative imports.

For everything else, copy the source from [`app/lib`](./app/lib), along with the hooks and primitives it imports.

### Run the site locally

CI uses Node 22, and `package.json` pins pnpm 9.

```sh
git clone https://github.com/Sammii-HK/prism.git
cd prism
pnpm install
pnpm dev      # http://localhost:3000
```

| Command | What it does |
| --- | --- |
| `pnpm build` | Rebuilds the registry, then builds the site |
| `pnpm start` | Serves the production build |
| `pnpm lint` | Icon lint and ESLint |
| `pnpm test` | Node test suites: icons, tokens, lab logic, registry, gallery and discovery |
| `pnpm exec playwright test` | Browser specs in `tests/` (needs a Playwright Chromium) |

## Usage

These assume the default `@/components/ui` alias after installing through the CLI.

**A button that tells the truth about waiting.** Resolve for success, throw for failure.

```tsx
"use client";
import { AsyncButton } from "@/components/ui/prism/components/async-button";

export function SaveButton() {
  return (
    <AsyncButton
      onPress={async () => {
        const response = await fetch("/api/save", { method: "POST" });
        if (!response.ok) throw new Error("Could not save");
      }}
    />
  );
}
```

**Toasts that do not flash.** Mount `<Toaster />` once, then call `toast` from anywhere. A promise that settles inside 400ms skips the loading state.

```tsx
"use client";
import { Toaster, toast } from "@/components/ui/prism/components/toast";

export function Publish({ publish }: { publish: () => Promise<void> }) {
  return (
    <>
      <button
        onClick={() =>
          toast.promise(publish(), {
            loading: "Publishing",
            success: "Published",
            error: "Could not publish",
          })
        }
      >
        Publish
      </button>
      <Toaster />
    </>
  );
}
```

**Stream an AI response.** You supply the stream from your own backend; no provider, model or API key is included. A `StreamSource` takes an `AbortSignal` and returns an async iterable of `text`, `tool_call`, `tool_result`, `error` and `done` events.

```tsx
"use client";
import { AIResponse } from "@/components/ui/prism/components/ai-response";
import { useAssistant, type StreamSource } from "@/components/ui/prism/hooks/assistant";

const source: StreamSource = async function* () {
  yield { t: 0, type: "text", text: "Hello from your own backend." };
  yield { t: 1, type: "done" };
};

export function Answer() {
  const a = useAssistant();
  return (
    <>
      <button onClick={() => a.start(source)}>Ask</button>
      <AIResponse
        phase={a.phase}
        text={a.text}
        steps={a.steps}
        sources={a.sources}
        stalledS={a.stalledS}
        error={a.error}
        onStop={a.stop}
        onRetry={() => a.start(source)}
      />
    </>
  );
}
```

## The colour system

Colour comes from a few small functions in [`gradient.ts`](./app/lib/primitives/gradient.ts):

```ts
pastelColour(xPc, yPc, time)   // soft pastel RGB from a position
cursorColour(xPc, yPc)         // vivid RGB
colourField(xPc, yPc, time)    // ambient background gradient
colourBlend(xPc, yPc, opacity) // three-circle blend
```

## Project structure

```
app/
  page.tsx           Home
  [slug]/            One demo and docs page per component
  components/        Searchable gallery
  expressions/       Three design languages, one behaviour contract
  lab/               Interaction lab
  showcase/          Darkroom, release console and synth
  docs/installation/ Install guide
  lib/
    components/      The components, one file each
    hooks/           Attention, latency, overlay, reduced motion and more
    primitives/      Colour functions, cursor glow, spotlight card
    expressions/     Luminous, Reserved and Editorial
    core/            Shared prop and behaviour contract
    registry.ts      Component metadata
  demos/             Demo for each component
packages/prism-ui/   npm package scaffolding (not published)
public/r/            Generated shadcn registry payloads
scripts/             Registry builder, lint, tests and screen recorder
tests/               Playwright specs
```

To record a component yourself (needs ffmpeg, a Playwright Chromium and the dev server):

```sh
npx tsx scripts/record.ts <slug> [duration_seconds]
```

Related: the playful, less usable experiments live in [chaos-components](https://github.com/Sammii-HK/chaos-components).

## Contributing

Issues and pull requests are welcome. Start with [CONTRIBUTING.md](./CONTRIBUTING.md).

## Licence

[MIT](./LICENSE). Copyright (c) 2026 Sammii Kellow.

## Built by

**Sammii Kellow**, design engineer in London: [sammii.dev](https://sammii.dev) · [GitHub](https://github.com/Sammii-HK) · [X](https://x.com/technicalyblond)
