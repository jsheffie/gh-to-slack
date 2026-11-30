# gh-to-slack

Shell scripts for macOS and Linux that format GitHub CLI (`gh`) output (PRs, issues, etc.) into rich text and copy it to the clipboard for pasting into Slack with clickable links and custom emoji.

## Scripts

- **`gh-clippy`** — formats GitHub PRs/issues (and `gh stack` stacks) as rich text for Slack
- **`gh-syms`** — creates branch-named symlinks for git repo directories

## Install

### Homebrew (recommended)

Works on macOS and on Linux ([Homebrew on Linux](https://docs.brew.sh/Homebrew-on-Linux)):

```bash
brew install jsheffie/tap/gh-to-slack
```

On Linux, also install the clipboard tool for your session from your distro
(see [Dependencies](#dependencies)).

### Manual

1. Create `~/bin` if it doesn't exist:

   ```bash
   mkdir -p ~/bin
   ```

2. Download the scripts and make executable:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/jsheffie/gh-to-slack/v1.1.0/scripts/gh-clippy.sh \
     -o ~/bin/gh-clippy && chmod +x ~/bin/gh-clippy

   curl -fsSL https://raw.githubusercontent.com/jsheffie/gh-to-slack/v1.1.0/scripts/gh-syms.sh \
     -o ~/bin/gh-syms && chmod +x ~/bin/gh-syms
   ```

3. Add `~/bin` to your PATH (if not already there):

   **zsh** (`~/.zshrc`):
   ```bash
   echo 'export PATH="$HOME/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc
   ```

   **bash** (`~/.bashrc`):
   ```bash
   echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
   ```

## Dependencies

- [`gh`](https://cli.github.com/) CLI (authenticated) - `gh-clippy` only
- [`jq`](https://jqlang.github.io/jq/) - `gh-clippy` only
- [`gh-stack`](https://github.com/github/gh-stack) extension - `gh-clippy stack` only
- `git` - `gh-syms` only
- A clipboard backend - `gh-clippy` only:
  - **macOS:** Swift runtime (ships with Xcode / Command Line Tools), used for `NSPasteboard`
  - **Linux, Wayland:** `wl-copy` from [`wl-clipboard`](https://github.com/bugaevc/wl-clipboard) (`pacman -S wl-clipboard`, `apt install wl-clipboard`)
  - **Linux, X11:** [`xclip`](https://github.com/astrand/xclip) (`pacman -S xclip`, `apt install xclip`)

On macOS the clipboard gets both an HTML and a plain-text version. `wl-copy`
and `xclip` hold one format per copy, so on Linux the clipboard holds HTML only.
Slack and MS Teams read the HTML, so links and emoji work the same; pasting into
a plain-text-only app gives the HTML source.

If no clipboard backend is available (for example over SSH), `gh-clippy` still
prints its terminal output, then reports why the copy failed and exits 1.

## Usage

### gh-clippy

List your recent PRs or issues formatted for Slack. Copies rich text to clipboard - paste into Slack (Cmd+V on macOS, Ctrl+V on Linux) for clickable links.

**Individual Developer Focused:**
Defaults to `@me` for status reporting.
```bash
gh-clippy pr                                 # Open, ready-for-review PRs
gh-clippy pr --all                           # All PRs
gh-clippy pr 12595 12593                     # Specific PRs
gh-clippy pr --limit 20                      # Up to 20 PRs
gh-clippy issue                              # Open issues assigned to me
gh-clippy issue --all                        # All issues
gh-clippy issue 42 57                        # Specific issues
gh-clippy issue --limit 5                    # Show 5 issues
gh-clippy pr huvrdata/huvr:pr:100            # PR 100 in huvrdata/huvr
gh-clippy pr acme/api:pr:7 acme/web:issue:9  # Two repos, a PR and an issue
gh-clippy pr django:pr:100                   # PR 100 in ~/workspace/django
gh-clippy pr django:pr:100 api:issue:99      # Local clones, listed order
```

Items from other repositories are named with a spec,
`<repo>:<pr|issue>:<number>`, where `<repo>` is either:

- **`owner/repo`** (contains a slash): fetched straight from GitHub with
  `gh ... -R owner/repo`. No local clone needed.
- **a directory name** under `~/workspace` (set `GH_CLIPPY_WORKSPACE` to use a
  different root): `gh` runs inside that clone and picks the GitHub repo from
  its git remote.

Explicitly named items print in the order given and ignore `--limit`, and PRs
and issues can be mixed in one list. Specs work from any directory, even one
that isn't a git repo at all; bare numbers and list mode still require the
current directory to be a GitHub repo. The spec's own type wins over the
subcommand (`gh-clippy pr api:issue:9` fetches issue 9). Output lines don't
include the repo name, but each `#number` links to the right repo.

Output is no longer re-sorted: `pr` and `issue` list in the order the GitHub CLI
returns, and named items list in the order you passed them. (`activity` still
sorts newest-first.)

**Stacked PRs:**

Formats a [`gh stack`](https://github.com/github/gh-stack) stack, one line per PR,
in stack order (bottom of the chain first).

```bash
gh stack view --json | gh-clippy stack   # pipe the stack JSON in
gh-clippy stack                          # or let gh-clippy fetch it
gh stack view --json | gh-clippy stack --teams   # MS Teams table
```

`gh-clippy stack` reads `gh stack view --json` from stdin when it is piped one,
and otherwise runs `gh stack view --json` itself in the current repo. Because the
piped JSON names its own repository, the piped form works from any directory.

`stack` is the only subcommand that reads stdin. Piping into any other one is an
error rather than a silent no-op — `gh stack view --json | gh-clippy pr` would
otherwise discard the JSON and print your open PRs, which overlap a stack enough
to look correct while answering a different question.

A stack prints in full: `--limit`, `--all`, `--user`, and item numbers are
rejected, since truncating or filtering a stack would misrepresent the chain.
Draft PRs are always shown — a draft in a stack is still part of it. Branches
added locally but not yet submitted have no PR to link, so they are skipped with
a note on stderr (the clipboard payload stays clean).

Requires the [`gh-stack`](https://github.com/github/gh-stack) extension:
`gh extension install github/gh-stack`.

**Team/Management Focused:**

```bash
gh-clippy activity                    # Recent issues & PRs (defaults to 10 each)
gh-clippy activity --user-display     # With linked usernames
gh-clippy activity --limit 5          # 5 items per section
gh-clippy pr --user octocat           # Open PRs by octocat
gh-clippy issue --user bob --user ben # Issues for multiple users
gh-clippy users                       # List collaborators with links
```

### gh-syms

Create branch-named symlinks for git directories in the current working directory. Running without a subcommand removes stale symlinks, creates fresh ones, then lists the result.

By default only directories named exactly `<prefix>` or `<prefix><N>` (e.g. `django`, `django2`, `django3`) are processed — not `django-old` or `django_bak`.

```bash
gh-syms django                        # Remove stale, create fresh, list
gh-syms django --verbose              # Same, with removal/creation details
gh-syms django list                   # List existing symlinks only
gh-syms django clean                  # Remove all symlinks for django* dirs
gh-syms django --no-strict-nums-only  # Also process django-old, django_bak, etc.
```

### Terminal Output

Terminal output shows a status icon per line. The `#number` for each PR or issue is a clickable hyperlink in supported terminals (iTerm2, Terminal.app, Warp, Ghostty, kitty, etc.).

Icons are drawn as images where the terminal supports it, and as ANSI-colored glyphs everywhere else:

| Terminal | Icons |
|---|---|
| iTerm2, WezTerm | images (iTerm2 inline image protocol) |
| kitty, Ghostty | images (kitty graphics protocol) |
| anything else, and inside tmux or other multiplexers | ANSI-colored glyphs |

Set `TERMINAL_ICONS=text`, `inline` (iTerm2 protocol) or `kitty` to override the detection.

### PR Status Emoji (Slack)

Each line is formatted as: `emoji title #number`. PRs use these status emoji:

| Emoji | State |
|---|---|
| `:git--merged:` | Merged |
| `:git--closed:` | Closed |
| `:git--draft:` | Draft |
| `:git--approved:` | Approved |
| `:git--changes-required:` | Changes requested |
| `:git--ready-for-review:` | Ready for review |

### Issue Status Emoji (Slack)

Issues use these status emoji:

| Emoji | State |
|---|---|
| `:git--issue:` | Open |
| `:git--closed:` | Closed |

## How It Works

1. Fetches PR/issue data as JSON via `gh`
2. Transforms it with `jq` into HTML (with `<a>` links) and plain text
3. Copies it to the clipboard: on macOS both formats via an inline Swift snippet (`NSPasteboard`), on Linux the HTML via `wl-copy` (Wayland) or `xclip` (X11). Slack preserves hyperlinks from the HTML type

## License

MIT
