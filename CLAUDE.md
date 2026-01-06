# OpenCode - AI Assistant Guide

This document provides comprehensive guidance for AI assistants working with the OpenCode codebase. OpenCode is an open-source AI coding agent built with a focus on terminal UI, provider agnosticism, and extensibility.

## Project Overview

**OpenCode** is an AI-powered development tool that runs as a CLI application with multiple interfaces (TUI, desktop app, web UI). It supports multiple AI providers, includes LSP integration, and features a client/server architecture.

### Key Characteristics

- **Runtime**: Bun 1.3+ (not Node.js)
- **Language**: TypeScript with strict typing
- **UI Framework**: SolidJS (for web, desktop, and TUI components)
- **Build System**: Turbo (monorepo management) + custom build scripts
- **Package Manager**: Bun (uses bun.lock, not package-lock.json)
- **Default Branch**: `dev` (not main/master)

### Repository Structure

```
opencode/
├── packages/
│   ├── opencode/          # Core CLI and server logic
│   │   ├── src/
│   │   │   ├── agent/     # Agent system
│   │   │   ├── cli/       # CLI commands and TUI
│   │   │   ├── server/    # Server implementation
│   │   │   ├── tool/      # Tool implementations (bash, edit, grep, etc.)
│   │   │   ├── provider/  # LLM provider integrations
│   │   │   ├── lsp/       # Language Server Protocol
│   │   │   ├── mcp/       # Model Context Protocol
│   │   │   ├── acp/       # Agent Client Protocol
│   │   │   ├── util/      # Utility functions
│   │   │   └── index.ts   # Entry point
│   │   ├── test/          # Test files
│   │   └── script/        # Build and utility scripts
│   ├── app/               # Shared web UI components (SolidJS)
│   ├── desktop/           # Tauri-based desktop application
│   ├── console/           # Console UI components
│   ├── web/               # Documentation website (Starlight/Astro)
│   ├── docs/              # Additional documentation (Mintlify)
│   ├── enterprise/        # Enterprise features
│   ├── slack/             # Slack bot integration
│   ├── plugin/            # Plugin system (@opencode-ai/plugin)
│   ├── sdk/               # JavaScript SDK
│   ├── script/            # Shared scripts
│   └── util/              # Shared utilities
├── sdks/
│   └── vscode/            # VS Code extension
├── .opencode/             # Project-specific OpenCode configuration
│   ├── agent/             # Custom agents
│   ├── command/           # Custom slash commands
│   ├── skill/             # Custom skills
│   ├── tool/              # Custom tools
│   └── opencode.jsonc     # Configuration file
├── .github/workflows/     # CI/CD workflows
├── script/                # Repository-level scripts
└── specs/                 # Design specifications
```

## Development Workflows

### Essential Commands

```bash
# Install dependencies
bun install

# Run in development mode (defaults to packages/opencode directory)
bun dev

# Run against a different directory
bun dev <directory>

# Run against the repo root
bun dev .

# Type checking
bun turbo typecheck

# Run tests
cd packages/opencode
bun test

# Build standalone executable
./packages/opencode/script/build.ts --single
```

### Running Different Components

```bash
# Web UI development
bun run --cwd packages/app dev

# Desktop app development (requires Rust/Tauri setup)
bun run --cwd packages/desktop dev

# Server in debug mode
cd packages/opencode
bun run --inspect=ws://localhost:6499/ ./src/index.ts serve --port 4096

# Attach TUI to server
opencode attach http://localhost:4096
```

### Regenerating SDK

When you modify the API or server code:

```bash
./script/generate.ts
```

This regenerates the JavaScript SDK and related files.

## Code Style Guide

OpenCode has specific style preferences that differ from typical TypeScript projects. Follow these guidelines strictly:

### Core Principles

1. **Keep functions cohesive**: Don't break out functions unless they're reusable or composable
2. **No unnecessary destructuring**: Avoid destructuring variables unless it adds clarity
3. **Avoid `else` statements**: Use early returns instead
4. **Minimize `try`/`catch`**: Prefer `.catch(...)` for promises when possible
5. **No `any` type**: Use precise types
6. **Avoid `let`**: Prefer `const` and immutable patterns
7. **Concise naming**: Single-word variable names when descriptive
8. **Use Bun APIs**: Leverage Bun-specific APIs like `Bun.file()` when applicable

### Examples

```typescript
// ✅ GOOD - Early return, no else
function process(value: string | undefined) {
  if (!value) return

  doSomething(value)
}

// ❌ BAD - Using else
function process(value: string | undefined) {
  if (value) {
    doSomething(value)
  } else {
    return
  }
}

// ✅ GOOD - Promise with .catch()
await fetch(url).catch(e => log.error(e))

// ❌ BAD - try/catch for simple promise
try {
  await fetch(url)
} catch (e) {
  log.error(e)
}

// ✅ GOOD - Precise types
function parse(data: unknown): Result {
  // ...
}

// ❌ BAD - Using any
function parse(data: any): any {
  // ...
}

// ✅ GOOD - Using Bun API
const file = Bun.file("path/to/file")
const content = await file.text()

// ❌ BAD - Using Node.js fs
import { readFile } from "fs/promises"
const content = await readFile("path/to/file", "utf-8")
```

### Formatting

- **No semicolons** (per prettier config)
- **Print width**: 120 characters
- Remove trailing commas when not needed

## Git Workflow

### Branch Strategy

- **Default branch**: `dev`
- **Feature branches**: Create from `dev`
- **Hotfixes**: May go to `dev` or specific version branches

### Commit Message Conventions

All commits must include a prefix indicating the scope:

- `docs:` - Documentation changes (packages/web)
- `tui:` - Terminal UI changes
- `core:` - Core functionality
- `ci:` - CI/CD changes
- `ignore:` - Changes to packages/app
- `wip:` - Work in progress
- `fix:` - Bug fixes
- `feat:` - New features

**Message Style**:
- Explain **WHY** from an end-user perspective, not WHAT was done
- Be specific, avoid generic messages like "improved agent experience"
- Use lowercase after the prefix
- No period at the end

**Examples**:

```bash
git commit -m "docs: clarify agent configuration options for new users"
git commit -m "tui: fix cursor position after command completion"
git commit -m "core: reduce memory usage during large file operations"
```

### Pull Request Guidelines

- Keep PRs small and focused
- Link relevant issues in the description
- Explain the problem and why your change fixes it
- Avoid verbose LLM-generated PR descriptions
- Check that similar functionality doesn't already exist

## Architecture & Key Concepts

### Agent System

OpenCode includes multiple agents with different capabilities:

- **build agent**: Full access for development work (default)
- **plan agent**: Read-only for analysis and exploration
- **general subagent**: For complex searches and multi-step tasks

Agents are configured in `.opencode/agent/` with markdown files defining their behavior.

### Tool System

Tools are the primary way agents interact with the environment:

- `bash.ts` - Execute shell commands
- `edit.ts` - Edit files
- `grep.ts` - Search file contents
- `ls.ts` - List files
- `lsp.ts` - Language Server Protocol integration
- `patch.ts` - Apply patches
- `read.ts` - Read files
- `webfetch.ts` - Fetch web content

Custom tools can be added in `.opencode/tool/`.

### Command System

Slash commands provide shortcuts for common tasks. Defined in `.opencode/command/` as markdown files with frontmatter:

```markdown
---
description: git commit and push
model: opencode/glm-4.6
subtask: true
---

commit and push

[instructions...]
```

### Session & Project Management

OpenCode can run multiple sessions for different projects. Key concepts:

- **Project**: A codebase being worked on
- **Session**: A conversation thread within a project
- **Worktree**: Different git worktrees per session

### Protocol Support

- **LSP**: Language Server Protocol for code intelligence
- **MCP**: Model Context Protocol for AI model integration
- **ACP**: Agent Client Protocol (see `packages/opencode/src/acp/`)

## Testing

### Running Tests

```bash
cd packages/opencode
bun test

# Run specific test file
bun test test/tool/grep.test.ts
```

### Test Structure

Tests are located in `packages/opencode/test/` mirroring the `src/` structure:

```
test/
├── tool/
│   ├── bash.test.ts
│   ├── grep.test.ts
│   └── read.test.ts
├── util/
└── server/
```

### Writing Tests

Use Bun's built-in test runner:

```typescript
import { test, expect } from "bun:test"

test("example test", () => {
  expect(true).toBe(true)
})
```

## Configuration

### Project Configuration

`.opencode/opencode.jsonc` is the main configuration file:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": ["STYLE_GUIDE.md"],  // Additional instruction files
  "provider": {                         // AI provider configuration
    "opencode": {
      "options": {}
    }
  },
  "mcp": {                              // Model Context Protocol servers
    "context7": {
      "type": "remote",
      "url": "https://mcp.context7.com/mcp"
    }
  },
  "tools": {                            // Enable/disable tools
    "github-triage": false
  }
}
```

### TypeScript Configuration

Uses `@tsconfig/bun` as the base configuration. The root `tsconfig.json` is minimal:

```json
{
  "$schema": "https://json.schemastore.org/tsconfig",
  "extends": "@tsconfig/bun/tsconfig.json",
  "compilerOptions": {}
}
```

### Turbo Configuration

`turbo.json` defines the build pipeline:

```json
{
  "tasks": {
    "typecheck": {},
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**"]
    }
  }
}
```

## Common Tasks for AI Assistants

### Adding a New Feature

1. Read existing code to understand patterns
2. Check if similar functionality exists
3. Follow the style guide strictly
4. Write tests if applicable
5. Update documentation if needed
6. Use appropriate commit prefix

### Fixing a Bug

1. Locate the bug in the codebase
2. Understand the root cause
3. Implement the minimal fix
4. Add regression test if appropriate
5. Commit with `fix:` prefix explaining user impact

### Adding a New Tool

1. Create file in `packages/opencode/src/tool/`
2. Implement the tool interface
3. Register in the tool system
4. Add tests in `test/tool/`
5. Document usage if needed

### Modifying Documentation

1. For website docs: edit files in `packages/web/`
2. Follow the docs agent style (`.opencode/agent/docs.md`)
3. Keep titles short (1-3 words)
4. Sections should be 2 sentences max
5. Use relaxed, friendly tone
6. Commit with `docs:` prefix

### Working with UI Components

1. Web/Desktop UI uses SolidJS (not React)
2. Use signals for reactivity: `createSignal`, `createMemo`
3. Components in `packages/app/`
4. Desktop wraps web UI with Tauri
5. TUI uses `@opentui/solid` for terminal rendering

## Important Notes

### DO

- Use parallel tool calls when possible (mentioned in AGENTS.md)
- Run commands from the repo root to maintain working directory
- Use specific types, avoid `any`
- Keep functions focused and inline unless reusable
- Leverage Bun APIs (Bun.file(), etc.)
- Check existing code before adding new functionality
- Write meaningful commit messages explaining user impact

### DON'T

- Use Node.js APIs when Bun APIs are available
- Create unnecessary abstractions
- Use verbose LLM-style commit/PR messages
- Add features without design review (check with maintainers first)
- Ignore the style guide preferences
- Push directly to `dev` without PR review
- Run tests from the repo root (use `cd packages/opencode`)

## Resources

### Documentation

- Main README: `/README.md`
- Contributing Guide: `/CONTRIBUTING.md`
- Style Guide: `/STYLE_GUIDE.md`
- Agents Guide: `/AGENTS.md`
- Project Spec: `/specs/project.md`
- Website: https://opencode.ai/docs

### Getting Help

- Discord: https://opencode.ai/discord
- GitHub Issues: https://github.com/anomalyco/opencode/issues
- Look for issues labeled: `help wanted`, `good first issue`, `bug`, `perf`

## Debugging

### VSCode Setup

See `.vscode/settings.example.json` and `.vscode/launch.example.json` for debugger configuration.

### Debug Server Separately

```bash
# Terminal 1 - Start server with debugging
cd packages/opencode
bun run --inspect=ws://localhost:6499/ ./src/index.ts serve --port 4096

# Terminal 2 - Attach TUI client
opencode attach http://localhost:4096
```

### Common Issues

- **Breakpoints not working**: Use `bun dev spawn` instead of `bun dev`
- **Type errors**: Run `bun turbo typecheck` to see all errors
- **Module resolution**: Ensure using `--conditions=browser` flag for TUI
- **SDK out of sync**: Run `./script/generate.ts`

## Version Information

- **Current Version**: See `packages/opencode/package.json` for version number
- **Bun Version**: 1.3.5 (specified in root `package.json`)
- **TypeScript**: 5.8.2 (from workspace catalog)

## Summary for AI Assistants

When working on OpenCode:

1. **Understand before changing**: Always read existing code first
2. **Follow the style guide**: No else, minimal try/catch, precise types, single-word names
3. **Use Bun**: Leverage Bun APIs, not Node.js equivalents
4. **Keep it simple**: Don't over-engineer or add unnecessary features
5. **Test appropriately**: Add tests for significant changes
6. **Commit correctly**: Use proper prefixes and explain user impact
7. **Default branch is `dev`**: Not main or master
8. **Respect PR guidelines**: Small, focused, well-explained changes

This is a sophisticated codebase with specific conventions. Take time to understand the patterns before making changes. When in doubt, check existing code for examples or ask maintainers.
