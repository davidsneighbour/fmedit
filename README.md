# fmedit

**fmedit** is a small, reusable Node.js (24+) CLI tool for inspecting and modifying front matter in Markdown files at scale.  
It is designed for structured note repositories (for example Obsidian vaults) and dotfiles-style content repositories where front matter needs to be kept consistent over time.

The tool is fully configuration-driven and safe by default, with a dry-run mode and optional backups.

## Features

* Recursively scan directories for Markdown files
* Configurable file extensions (`.md`, `.mdx`, `.markdown`, etc.)
* Read and modify YAML front matter using dot-paths
* Ensure properties exist with default values
* Force-set (overwrite) properties when required
* JSON-based configuration
* Dry-run support (no file changes)
* Optional `.bak` backups before writing
* Structured logging to `~/.logs/`
* Node.js 24+ and ESM-first
* Strict TypeScript, no `any`

## Requirements

* Node.js **24.0.0 or newer**
* npm (or compatible package manager)

## Installation

Clone or copy the tool into a repository where you want to use it (for example your Obsidian notes repo or dotfiles repo).

```bash
npm install
npm run build
````

After building, the CLI entry point is:

```bash
node dist/fmedit.mjs
```

You can also wire it into `package.json` scripts if desired.

## Basic Usage

### Dry run (recommended)

```bash
node dist/fmedit.mjs --config ./fmedit.config.json --dry-run --verbose
```

This shows what would change without writing anything.

### Apply changes

```bash
node dist/fmedit.mjs --config ./fmedit.config.json --write
```

### Apply changes with backups

```bash
node dist/fmedit.mjs --config ./fmedit.config.json --write --backup
```

Each modified file will get a `.bak` copy before being overwritten.

## Configuration File

`fmedit` is driven by a JSON config file.

### Example: `fmedit.config.json`

```json
{
  "rootDir": ".",
  "include": ["notes/**/*.md", "docs/**/*.mdx"],
  "exclude": ["**/node_modules/**", "**/.git/**"],
  "extensions": ["md", "mdx", "markdown"],
  "rules": [
    { "path": "draft", "mode": "set", "value": false },
    { "path": "tags", "mode": "ensure", "value": [] },
    { "path": "layout", "mode": "ensure", "value": "post" },
    { "path": "updated", "mode": "set", "value": "{{ISO_DATE}}" }
  ],
  "write": false,
  "backup": true,
  "logToFile": true
}
```

## Configuration Options

### Root options

| Property     | Type     | Description                            |
| ------------ | -------- | -------------------------------------- |
| `rootDir`    | string   | Base directory for all glob patterns   |
| `include`    | string[] | Glob patterns for files to include     |
| `exclude`    | string[] | Glob patterns to ignore                |
| `extensions` | string[] | Allowed file extensions (without dots) |
| `write`      | boolean  | Whether files should be written        |
| `backup`     | boolean  | Create `.bak` files before writing     |
| `logToFile`  | boolean  | Write logs to `~/.logs/`               |

CLI flags always override config values.

## Rules

Rules define how front matter is inspected and modified.

### Rule format

```json
{
  "path": "author.name",
  "mode": "ensure",
  "value": "Patrick"
}
```

### Rule properties

| Property | Description                                                         |
| -------- | ------------------------------------------------------------------- |
| `path`   | Dot-path into front matter (`author.name`, `seo.description`, etc.) |
| `mode`   | `"ensure"` or `"set"`                                               |
| `value`  | Value to apply (any JSON-compatible type)                           |

### Rule modes

#### `ensure`

* Adds the property **only if it does not exist**
* Existing values are preserved

#### `set`

* Always sets the property
* Existing values are overwritten if different

## Dynamic Values

### `{{ISO_DATE}}`

If a rule value contains `{{ISO_DATE}}`, it is replaced at runtime with the current ISO timestamp.

Example:

```json
{
  "path": "updated",
  "mode": "set",
  "value": "{{ISO_DATE}}"
}
```

Result:

```yaml
updated: 2025-01-12T08:17:44.233Z
```

## CLI Options

```text
--config <path>        Path to config JSON (required)
--root <dir>           Override rootDir from config
--include <globs...>   Override include globs
--exclude <globs...>   Override exclude globs
--ext <list>           Comma-separated extensions
--dry-run              Do not write files
--write                Write changes
--backup               Enable backups
--no-backup            Disable backups
--log-to-file          Enable log file
--no-log-to-file       Disable log file
--verbose              Verbose output
--help                 Show help
```

## Logging

When enabled, logs are written to:

```text
~/.logs/setup-log-YYYYMMDD-HHMMSS.log
```

This includes all actions, warnings, and errors from a run.

## Safety Notes

* Dry-run mode is the default unless `--write` is specified.
* Backups are enabled by default unless explicitly disabled.
* Files without front matter are handled correctly (front matter is added).
* Invalid files do not stop the run; errors are logged and processing continues.

## Typical Use Cases

* Enforcing consistent front matter in Obsidian vaults
* Adding missing metadata fields across many notes
* Updating timestamps automatically
* Normalising blog post metadata
* One-off migrations of content repositories

## License

MIT License

Copyright (c) 2025 Patrick Kollitsch

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Roadmap Ideas

* Conditional rules (only update when empty, when value matches, etc.)
* Array helpers (append unique values)
* YAML formatting controls
* Per-directory rule overrides
* JSON schema validation for config

If you want any of these, extend `Rule` and `applyRule` accordingly.

