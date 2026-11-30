# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Shell scripts (macOS and Linux) that format GitHub CLI (`gh`) output (PRs, issues, etc.) into rich text and copy it to the clipboard for pasting into Slack with clickable links and custom emoji.

## Architecture

Scripts live in `scripts/`:

**`gh-clippy.sh`** — formats GitHub PRs/issues as rich text for Slack:
1. Calls `gh` CLI to fetch JSON data
2. Uses `jq` to transform JSON into HTML (with `<a>` links) and plain text
3. `finish()` copies to the clipboard via `copy_to_clipboard()`, prints the terminal rendering, and exits. Every subcommand ends there; never add another clipboard call site.
   - macOS: inline Swift snippet (`swift -e`) with `NSPasteboard`, writing both HTML and plain-text types
   - Linux: `wl-copy --type text/html` (Wayland) or `xclip -t text/html` (X11). These hold one format per copy, so Linux gets HTML only
   - No backend: output is still printed, then the reason goes to stderr and the exit status is 1

Slack preserves hyperlinks from the HTML type.

Terminal icons (`render_icon`) are images via the iTerm2 protocol (iTerm2, WezTerm) or the kitty graphics protocol (kitty, Ghostty), else ANSI glyphs. `TERMINAL_ICONS=text|inline|kitty` overrides detection.

### Item specs

`<repo>:<pr|issue>:<number>` arguments (`parse_spec`, `fetch_item`) name items in other repos. A `<repo>` with a slash is a GitHub `owner/repo`, fetched with `gh ... -R`; without one it is a directory under `GH_CLIPPY_WORKSPACE` (default `~/workspace`) and `gh` runs inside that clone. Prefer `owner/repo` when generating specs from GitHub data (search results, URLs): it needs no local clone.

### The `stack` subcommand

`gh stack view --json` reports only `.pr.{number,url,state}` per branch, but the
renderers need the full `PR_JSON_FIELDS` set. `fetch_stack_json()` therefore
*hydrates*: it re-fetches each PR by number and emits objects in the same shape
list mode produces, so all four renderers are reused without modification. Adding
a field to the stack output means changing the hydration step, never a renderer.

The repository for each `gh pr view` comes from `.pr.url`, not the cwd — piped
JSON may describe a repo other than the current directory. Stdin is read only
when it is a pipe (`[ -p /dev/fd/0 ]`), not merely when it is not a TTY, so
`</dev/null` and inherited descriptors fall through to self-fetch instead of
blocking on a read that never returns.

`stack` is also the only subcommand that reads stdin at all. A guard before the
`users` short-circuit rejects a pipe into any other subcommand, because silently
ignoring it produces a plausible-looking listing that answers a different
question (`... | gh-clippy pr` prints open PRs, which overlap a stack heavily).
The guard sniffs the first 200 bytes for `"branches"` to suggest `stack` by name.

**`gh-syms.sh`** — creates branch-named symlinks for git repo directories:
1. Finds real directories in CWD matching a given prefix (e.g. `django`, `django2`, `django3`)
2. Reads each directory's current git branch
3. Removes old symlinks targeting those directories (matched by `readlink` target)
4. Creates symlinks of the form `<dirname>-<branch>` → `<dirname>`
5. Lists the current symlinks

Default run (no subcommand) does all three phases: remove → create → list.

## Running

### gh-clippy.sh

```bash
# Open, ready-for-review PRs authored by you
./scripts/gh-clippy.sh pr

# All PRs (merged, closed, draft, etc.)
./scripts/gh-clippy.sh pr --all

# Specific PRs by number
./scripts/gh-clippy.sh pr 12595 12593

# Open issues assigned to you
./scripts/gh-clippy.sh issue

# All issues (open + closed)
./scripts/gh-clippy.sh issue --all

# Specific issues by number
./scripts/gh-clippy.sh issue 42 57

# PRs of a gh-stack, in stack order (piped, or self-fetched)
gh stack view --json | ./scripts/gh-clippy.sh stack
./scripts/gh-clippy.sh stack
```

### gh-syms.sh

```bash
# Remove stale symlinks, create fresh ones, list (default)
./scripts/gh-syms.sh django

# Same with verbose removal/creation output
./scripts/gh-syms.sh django --verbose

# List existing symlinks only
./scripts/gh-syms.sh django list

# Remove all symlinks for django* directories
./scripts/gh-syms.sh django clean

# Also process django-old, django_bak, etc. (default is strict: django, django2, django3 only)
./scripts/gh-syms.sh django --no-strict-nums-only
```

## Dependencies

- `gh` CLI (authenticated) - required for `gh-clippy.sh` only
- `jq` - required for `gh-clippy.sh` only
- Clipboard backend - required for `gh-clippy.sh` only: Swift runtime (Xcode / Command Line Tools) on macOS, `wl-clipboard` (Wayland) or `xclip` (X11) on Linux
- `git` — required for `gh-syms.sh`

## Conventions

- Scripts use `set -euo pipefail`
- Scripts must run on both macOS (bash 3.2, BSD tools) and Linux (GNU tools): no `sed -i`, no unwrapped `base64`, no bash 4+ features. CI (`.github/workflows/ci.yml`) runs shellcheck and smoke tests on both
- PR state is mapped to custom Slack emoji (`:git--merged:`, `:git--approved:`, etc.) via jq
- Output lines carry no date: `emoji title #number` (`activity` still sorts by `updatedAt`)

## Versioning

All scripts share the same repo release version. When updating the `VERSION` variable in any script, update it in **all** scripts at the same time:
- `scripts/gh-clippy.sh`
- `scripts/gh-syms.sh`

## GitHub CLI

When viewing GitHub issues, always use `--json` format to avoid GraphQL deprecation warnings:
```bash
gh issue view <number> --json title,body,labels,state,comments
```
Never use bare `gh issue view <number>` without `--json`.

## Allowed Bash Permissions

The following GitHub CLI read operations are pre-approved:
- `gh issue view` / `gh issue list` — read issue data
- `gh pr view` / `gh pr list` — read PR data
- `mkdir -p` — create directories
- `$()` — command substitution, when the command contains `$(cat <<EOF` (used for multi-line strings in git commits, gh CLI, etc.)
