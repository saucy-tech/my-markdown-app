# Marky - as seen on warp.dev/learn

Marky is a local-first desktop app backed by plain Markdown and HTML files. It offers a writing experience like Notion or Apple Notes, but for Markdown, and is the sample project used by the [Warp Factories introductory course](https://warp.dev/learn).

## What is Marky?

- **Feels familiar.** `/` commands, Markdown shortcuts, and file properties / frontmatter are supported.
- **Agent ready.** Point your agent at your notes folder to start collaborating. Marky live-reloads as your agent edits.

## Getting started

Install the prerequisites:

- [Node.js](https://nodejs.org/en/download) 22 (22.13 or newer, and <25 per `engines` in `package.json`; see `.nvmrc`)
- [pnpm](https://pnpm.io/installation)
- macOS desktop builds: Xcode Command Line Tools via `xcode-select --install`

Then from the repo root:

```sh
pnpm install
pnpm dev:desktop
```

To build a production bundle:

```sh
pnpm bundle:desktop:mac
# or for windows:
pnpm bundle:desktop:win
# or for linux:
pnpm bundle:desktop:linux
```

Bundles are written to `apps/desktop/release/`; build each platform's artifacts on that platform. Arm64 variants are available as `pnpm bundle:desktop:win:arm64` and `pnpm bundle:desktop:linux:arm64`. See [`apps/desktop/README.md`](./apps/desktop/README.md) for more detail.

## Repository structure

This repo is a pnpm workspace:

```text
.
├── apps
│   ├── desktop        # Electron desktop app (@marky/desktop)
│   └── error-monitor  # Local error monitor that groups errors and sends signed webhooks
├── config             # React Compiler audit configuration
├── packages
│   ├── editor         # Framework-agnostic Markdown editor core (Tiptap + Markdown conversion)
│   ├── error-reporter # Sentry-shaped error reporting client for the error monitor
│   ├── runtime        # Runtime injected into HTML Apps and Embeds
│   └── ui             # Shared React editor UI built on the editor core
└── scripts            # Repo scripts (React Compiler audit, course backlog seeding)
```

See [`apps/error-monitor/README.md`](./apps/error-monitor/README.md) for the error monitor's configuration and API.

## Common commands

From the repo root:

```sh
pnpm install              # install dependencies
pnpm dev:desktop          # run the desktop app in dev
pnpm dev:error-monitor    # run the local error monitor
pnpm build:desktop        # build packages, typecheck, and build the desktop app
pnpm typecheck            # typecheck every workspace package that defines the script
pnpm test                 # run unit tests
pnpm test:e2e             # build the desktop app and run its Playwright e2e tests
pnpm check                # run Biome
pnpm check:react-compiler # verify the React Compiler handles every component
```

## License

Marky is licensed under the [MIT License](./LICENSE).
