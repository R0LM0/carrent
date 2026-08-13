# Carrent

Carrent is a desktop GUI for project-scoped coding agents. It brings agent
threads, runtime controls, approvals, terminal sessions, and project context
together in one workspace.

> Carrent is a hobby project under active development. Major changes may happen
> at any time, and features and APIs may change without notice. Thank you to
> everyone who has taken an interest in and supported the project.

## Requirements

- [Bun](https://bun.sh/) 1.3+ for building and running from source.
- [Kimi Code](https://moonshotai.github.io/kimi-code/en/guides/getting-started)
  as the agent runtime. Carrent does not bundle the agent; it detects a local
  Kimi Code installation (`kimi` on your `PATH`, `~/.kimi-code`) and drives it
  over [Agent Client Protocol](https://agentclientprotocol.com/) (ACP).

## Using Carrent

Carrent organizes agent work around a few core concepts:

- **Workspaces** group related projects into a long-lived work context.
- **Projects** reference a local working directory (no Git repository
  required). Import a directory once and reuse it across workspaces.
- **Threads** are project-scoped conversations with the coding agent. Each
  thread keeps its history, attachments, and run configuration, and can be
  pinned, archived, or resumed across app launches.
- **Runs** are single agent executions inside a thread. During a run you can
  watch the agent activity trail (reasoning steps, tool calls, shell
  commands), respond to **approval requests** before controlled actions
  proceed, and review the changes the run produced.
- **Terminal tabs** give each project interactive shell sessions inside the
  app, shared across windows.
- **Plan Mode** limits the agent to exploration and design until you approve a
  plan and let it execute.

Settings cover runtime setup and provider profiles, usage stats, agent memory,
global agent instructions (`~/.agents/AGENTS.md`), and the optional local MCP
server that exposes Carrent skills to runtimes.

## Development

Requires [Bun](https://bun.sh/).

```bash
bun install
bun run dev:desktop
```

`bun install` also downloads the Electron binary via `postinstall`.

Useful commands:

```bash
bun run dev            # Run all workspace dev tasks (Turbo)
bun run dev:desktop    # Desktop app with electron-vite HMR
bun run dev:web        # Run the landing site
bun run build          # Build all packages and apps
bun run lint           # Lint the workspace (oxlint)
bun run typecheck      # Type-check the workspace
bun run fmt            # Format the repo (oxfmt)
bun test               # Run tests (bun:test)
```

Targeted tests for desktop runtime modules:

```bash
cd apps/desktop && bun test electron/runtime
```

### Building an installer

```bash
cd apps/desktop && bun run dist
```

This runs `electron-vite build` and packages the app with electron-builder
into `apps/desktop/release/`. Only macOS targets (`dmg`, `zip`) are
configured at the moment.

### Contributor docs

- `AGENTS.md` — repository guidelines: structure, commands, coding style,
  testing rules, and commit/PR conventions.
- `CONTEXT-MAP.md` and `apps/desktop/CONTEXT.md` — domain language used
  across the codebase (Workspaces, Threads, Runs, Runtimes, and more).
- `docs/adr/` — architecture decision records for runtime, ACP, and
  windowing choices.

## Repository Structure

- `apps/desktop` - Electron desktop app
- `apps/landing` - Astro landing site
- `packages/ui` - Shared UI components and styles
