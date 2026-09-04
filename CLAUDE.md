# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Remotion video project — a React-based framework for creating videos programmatically. Videos are composed as React components rendered frame-by-frame. Tailwind CSS v4 is enabled via `@remotion/tailwind-v4`.

## Commands

- `npm run dev` — Start the Remotion Studio preview (interactive browser UI for previewing compositions)
- `npm run build` — Bundle the project for deployment
- `npm run lint` — Run ESLint on `src/` and TypeScript type checking (`eslint src && tsc`)
- `npx remotion render` — Render a video (defaults to the composition defined in the project)
- `npx remotion render MyComp out/video.mp4` — Render a specific composition to a file

## Architecture

**Entry point chain:** `src/index.ts` → `src/Root.tsx` → `src/Composition.tsx`

- `src/index.ts` — Registers the root component with Remotion via `registerRoot()`
- `src/Root.tsx` — Top-level component that mounts all compositions; new compositions go here
- `src/Composition.tsx` — Defines compositions using `<Composition>` with video dimensions, duration, fps, and the component to render. Each composition has a `calculateMetadata` function for dynamic props/duration.

**Config:** `remotion.config.ts` sets output format (JPEG), enables overwrite, and wires Tailwind v4 into Webpack.

## Remotion Conventions

- A **Composition** declares video metadata (width, height, fps, duration) and maps to a React component that receives frame data via Remotion hooks (`useCurrentFrame`, `useVideoConfig`, etc.)
- Duration is specified in frames, not seconds (`durationInFrames: 60` at `fps: 30` = 2 seconds)
- The current composition ID is `MyComp` (1280x720, 30fps, 60 frames)
- `calculateMetadata` can dynamically override props, duration, dimensions, and fps at render time

## Code Style

- Prettier: 2-space indent, no tabs, bracket spacing
- ESLint: Remotion's flat config (`@remotion/eslint-config-flat`)
- TypeScript strict mode with `noUnusedLocals`
