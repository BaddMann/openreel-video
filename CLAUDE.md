# CLAUDE.md - OpenReel Video Editor

This document provides essential context for AI assistants working on the OpenReel codebase.

## Project Overview

OpenReel is a professional, browser-based video editor (open-source CapCut alternative). All processing runs client-side using WebCodecs, WebGPU, and FFmpeg.wasm — no cloud uploads. The project also includes a standalone image editing app.

## Repository Structure

**Monorepo** managed with pnpm workspaces:

```
openreel-video/
├── apps/
│   ├── web/              # Main video editor (React + Vite)
│   └── image/            # Standalone image editor (React + Vite)
├── packages/
│   ├── core/             # Shared engines: video, audio, graphics, export, timeline
│   └── ui/               # Shared Radix UI component library (30+ components)
├── .github/workflows/    # CI/CD (ci.yml, claude.yml, code review)
├── pnpm-workspace.yaml
├── tsconfig.base.json
└── package.json          # Root workspace scripts
```

### Key directories within `apps/web/src/`

| Directory | Purpose |
|-----------|---------|
| `components/editor/` | Editor panels: Timeline, Preview, Inspector |
| `stores/` | Zustand state stores (project, engine, timeline, UI, theme) |
| `hooks/` | Custom React hooks (keyboard shortcuts, router, recovery) |
| `services/` | Business logic (auto-save, media storage, service worker) |
| `bridges/` | Coordination layer between UI and core engines |
| `workers/` | Web Workers for background processing |

### Key directories within `packages/core/src/`

| Directory | Purpose |
|-----------|---------|
| `timeline/` | Clip and track management, nested sequences |
| `video/` | Video processing pipeline |
| `audio/` | Audio effects and mixing |
| `graphics/` | Canvas/Three.js rendering, stickers, SVG animations |
| `text/` | Subtitle engine, text rendering |
| `export/` | Export engine (video/audio/image) |
| `effects/` | Blend modes, expressions |
| `animation/` | Keyframe animation system |
| `actions/` | Action system with undo/redo |
| `wasm/` | AssemblyScript WASM modules (FFT, WAV, beat detection) |
| `storage/` | IndexedDB serialization |

## Tech Stack

- **Framework**: React 18.3 + TypeScript 5.4 (strict mode)
- **Build**: Vite 5.3
- **State**: Zustand 4.5 with selectors and subscribeWithSelector
- **Styling**: TailwindCSS 3.4 + Radix UI primitives
- **Media**: WebCodecs API, FFmpeg.wasm (multithreaded), MediaBunny, Web Audio API
- **3D**: Three.js 0.182
- **Storage**: IndexedDB via idb-keyval
- **WASM**: AssemblyScript 0.27 (FFT, WAV, beat detection modules)
- **Testing**: Vitest 1.6 + @testing-library/react + fast-check
- **Linting**: ESLint 9 (flat config) — no Prettier
- **Deployment**: Cloudflare Pages via Wrangler

## Common Commands

All commands run from the repository root:

```bash
pnpm install              # Install all dependencies (use --frozen-lockfile in CI)
pnpm dev                  # Start web app dev server (http://localhost:5173)
pnpm build                # Build WASM modules + web app
pnpm build:wasm           # Build only AssemblyScript WASM modules
pnpm test                 # Run all tests once (pnpm -r test:run)
pnpm test:watch           # Run tests in watch mode
pnpm typecheck            # TypeScript type checking across all packages
pnpm lint                 # ESLint across all packages
pnpm clean                # Remove build artifacts
pnpm deploy               # Build + deploy to Cloudflare Pages (production)
pnpm deploy:preview       # Build + deploy preview environment
```

## CI Pipeline

GitHub Actions (`.github/workflows/ci.yml`) runs on push/PR to main:

1. **Test & Lint**: `pnpm install --frozen-lockfile` → `pnpm typecheck` → `pnpm lint` → `pnpm test`
2. **Build**: `pnpm build` (depends on test passing)

Always ensure `pnpm typecheck`, `pnpm lint`, and `pnpm test` pass before pushing.

## Code Conventions

### TypeScript
- **Strict mode** is enforced — no `any` (use `unknown` or proper types)
- Prefer `interface` over `type` for object shapes
- Unused variables prefixed with `_` are allowed (ESLint configured)
- Path aliases: `@/` → app src, `@openreel/core` → core package, `@openreel/ui` → UI package

### Naming
- Components: `PascalCase` (files and exports)
- Functions/variables: `camelCase`
- Constants: `UPPER_SNAKE_CASE`
- Files: `kebab-case.ts` or `PascalCase.tsx` for components

### React Patterns
- Functional components with hooks only
- `React.lazy()` + `Suspense` for code splitting
- `useCallback`/`useMemo` for performance-critical paths
- Zustand selectors for state access: `useProjectStore((state) => state.project)`

### State Management
- All edits go through the action system (`ActionExecutor` + `ActionHistory`) for undo/redo
- State updates are immutable (Immer used in core)
- Stores in `apps/web/src/stores/`, main store is `project-store.ts`

### Styling
- TailwindCSS utility classes — no custom CSS unless necessary
- Dark mode via class strategy
- Radix UI components wrapped in `packages/ui/` with consistent styling
- `cn()` utility (from `@openreel/ui`) for conditional class merging

### Comments
- Comment WHY, not WHAT — skip obvious comments
- JSDoc for public API exports in core package
- No orphaned TODO comments without linked issues

### Commit Messages
Follow conventional commits:
```
feat: add crossfade transition effect
fix: resolve timeline scrubbing lag
docs: update API documentation
refactor: simplify video processing pipeline
test: add tests for audio mixer
perf: optimize waveform rendering
chore: update dependencies
```

## Testing

- **Framework**: Vitest with `jsdom` environment (web/image apps) or `node` environment (core)
- **File patterns**: `*.test.ts`, `*.test.tsx`, `*.spec.ts`
- **Setup**: `apps/web/src/test/setup.ts` for browser API mocks
- Test utilities: `@testing-library/react` for components, `fast-check` for property-based testing
- Write a failing test before fixing bugs when possible

## Build & Performance Notes

- Vite manual chunks split vendor code: `vendor-react`, `zustand`, `radix`, `three`, plus editor-specific chunks
- Web Workers handle heavy processing off the main thread
- LRU frame cache for video playback performance
- SharedArrayBuffer required for FFmpeg.wasm multithreading (COOP/COEP headers configured)
- Service worker provides PWA offline support

## Architecture Decisions

- **Client-side only**: No server-side processing. All video/audio/image processing happens in the browser
- **Action-based editing**: Every edit is an `Action` object enabling full undo/redo
- **Bridge pattern**: `bridges/` layer coordinates between React UI and core engines
- **IndexedDB persistence**: Projects auto-save to IndexedDB, with recovery on reload
- **WASM for compute**: CPU-intensive audio analysis (FFT, beat detection, WAV) compiled from AssemblyScript

## Browser Support

- Chrome 94+, Edge 94+, Firefox 130+, Safari 16.4+
- Full WebCodecs support required

## Important Files

| File | Description |
|------|-------------|
| `apps/web/src/stores/project-store.ts` | Main project state (~122KB, central to the app) |
| `packages/core/src/export/export-engine.ts` | Video/audio export pipeline |
| `packages/core/src/timeline/clip-manager.ts` | Timeline clip management |
| `packages/core/src/graphics/graphics-engine.ts` | Canvas/Three.js rendering |
| `apps/web/src/components/editor/` | All editor UI panels |
| `apps/web/vite.config.ts` | Vite config with custom COOP/COEP headers |
| `tsconfig.base.json` | Base TypeScript config (ES2022 target, strict) |

## Pitfalls & Gotchas

- `project-store.ts` is very large — changes here require careful review and testing
- WASM modules must be rebuilt (`pnpm build:wasm`) after modifying `packages/core/src/wasm/` AssemblyScript files
- SharedArrayBuffer requires specific COOP/COEP headers — these are configured in `apps/web/vite.config.ts` and `apps/web/public/_headers`
- The image app (`apps/image/`) is a separate product with its own deployment — changes there don't affect the main video editor
- ESLint uses the new flat config format (v9) — do not use `.eslintrc` files
- No Prettier — formatting is handled by ESLint rules only
