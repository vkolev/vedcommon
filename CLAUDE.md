# CLAUDE.md

vedcommon is the Go module `github.com/vkolev/vedcommon` (public, MIT):
the parts shared by two editors of the same author, both written in Go
with [Gio](https://gioui.org) for macOS. It starts empty; code moves in
from the two apps in phases (see `TEMP_TODO.md`).

## The two apps (private repositories, sibling folders)

- **vedit**: `../vedit` (`~/adventOfCode/vedit`), module `vedit`. A
  code editor: LSP, DAP, git, terminal, HTTP client, AI assistant. Read
  its `CLAUDE.md` and `docs/contributing/` (architecture, editor,
  testing) before moving anything out of it.
- **vedsql**: `../vedsql` (`~/adventOfCode/vedsql`), module `vedsql`.
  An SQL editor (SQLite, PostgreSQL, MySQL/MariaDB). It began on
  2026-12-13 as a copy of vedit's `buffer`, `editor`, `syntax`, `config`
  and parts of `ui`; read its `CLAUDE.md`.

Both follow the same working rules, and so does this repository:

- **Plan first.** For a non-trivial change, present the approach (what,
  where, alternatives, open choices) and wait for a go-ahead.
- `TEMP_TODO.md` is the current work: tick items `[x]` when done, with
  what was decided (dated). Ideas for later go to `NICE_TO_HAVE.md`.
- No `Co-Authored-By` or any other AI attribution in commits or PRs.
- Comments and docs in plain, short English; each file starts with a
  comment on what it does and the decisions behind it.

## Rules for this module

- **No app names in code.** Nothing says "vedit" or "vedsql": the app
  passes in what differs (its name, config folder, default theme,
  temp-file prefix, embedded files). A test should grep for both names.
- **No dependency on an app.** vedcommon never imports `vedit/…` or
  `vedsql/…`; app-only features (LSP, git, HTTP, SQL) hook in through
  small interfaces or func fields that the app sets.
- **Packages without drawing stay without drawing**: `buffer`,
  `charset`, `search`, `fonts`, `syntax`, `editor`, `settings`/`theme`
  never import Gio's `op`, `layout`, `widget`. Drawing code goes in its
  own package(s), added in the last phase.
- **Keep package names** (`buffer`, `editor`, `syntax`…) so that moving
  is an import-path rewrite: `vedit/buffer` →
  `github.com/vkolev/vedcommon/buffer`.
- Tests move with their package and must pass here alone:
  `go test ./...`, `go test -race ./...`, `go vet ./...`, `gofmt -l .`.
- Dependencies stay few: what the two apps already share (Gio,
  BurntSushi/toml, gotreesitter, golang.org/x/text, x/image). After a
  `go.mod` change both apps must run `go run ./cmd/mknotices`.
- Versions: semver tags `v0.x.y`. An app pushes only against a tagged
  version (no `replace` directive committed in an app).

## Local development

A `go.work` one folder up (in `~/adventOfCode`, never committed) lets
both apps build against the working copy here:

```sh
cd ~/adventOfCode
go work init ./vedcommon ./vedit ./vedsql
```

Both apps' `.gitignore` already ignore `go.work`. Before pushing an app,
tag vedcommon, bump the app's `require` line, and build once with
`GOWORK=off go build ./...` to check that the tag alone is enough.

## What is shared: inventory (2026-12-17)

Diffs counted between `../vedit` and `../vedsql` at that date. "Name
only" means the files differ just in the words vedit / vedsql (comments,
import paths).

### Without drawing: phase 1 and 2

| Package | State | Before it can move |
|---|---|---|
| `charset` | name only | nothing |
| `search` | identical | nothing |
| `fonts` (+ embedded OpenMono, OFL) | name only | nothing |
| `buffer` | name only, plus the temp-file prefix in `file.go` (`.vedit-*`) | prefix as a parameter or a neutral one (`.tmp-*`) |
| `syntax` (+ `gencatalog`, `catalog_gen.go`, `queries/`) | name only, except `native.go` | vedit's HTTP highlighter (`syntax/http.go`, imports `vedit/vehttp/httpfile`) stays in vedit: export the natives registry (`syntax.RegisterNative`) and register it from vedit |
| `editor` (`document.go`, `autoclose.go`, `encoding.go`) | `document.go`: ~100 lines differ | vedit: LSP sync fields and `LSPPos`/`LSPOffset` (imports `vedit/lsp`) move out behind an edit hook called **before** the buffer changes (positions are in the old text); vedsql: `Title`, `NewUntitled`, `langPath` come in |
| `config/themes.go` + 4 third-party themes | ~40 lines differ | default theme ID and the parent theme as parameters; vedit's `[terminal]` table and vedsql's `success` colour: one theme schema with optional tables, or an extension hook; the apps keep their own `*-dark`/`*-light` themes |
| `config/keymap.go` | template text differs | the template as a parameter |
| `config/config.go` | diverged (app settings) | only the generic part moves: `Dir` (app name, `$<APP>_CONFIG_DIR`), `Path`, `ThemesDir`, `QueriesDir`, `SetValue`, `SetTOMLKey`, `RemoveTOMLKey`, `SetTableValue`. `Config`, `Default()`, `configTemplate` stay in each app. vedit's `config` imports `dap` and `lsp`: they must not come along |

### Drawing (Gio): phase 3 and 4

All of it is in `package ui` with unexported names, and it draws with
package-level colours (`colText`, `colAccent`… set by `applyTheme`).
Moving any of it needs an exported API and a colour/theme value the
widgets read (instead of globals). Many pieces are methods on `*UI`
that mix the frame (shared) with the app's content (not shared).

**The way to share it: components, not a framework.** vedcommon gives
the frame of each piece; the app passes the content in (callbacks,
slots, item lists). Each app keeps its own `layoutBody`, which puts the
pieces together: vedit has six side panels and HTTP / preview splits,
vedsql one sidebar; that's a few lines each, not worth abstracting.

Building blocks (phase 3):

| File (`ui/`) | State |
|---|---|
| `palette.go` | identical, no `*UI` |
| `split.go` (Resizer) | identical: every panel split in both apps |
| `tooltip.go`, `quit_darwin.go`, `quit_other.go` | identical (tooltip has one `*UI` method) |
| `commands.go` (Commands, bindings) | 2 lines differ |
| `wrap.go`, `cells.go` | name only |
| `keymap_user.go` | 4 lines; methods on `*UI` |
| helpers in `theme.go`, `helpers.go`, `tooltip.go`… | `fill`, `fillRect`, `withBg`, `hline`, `popupFrame`, `inputBox`, `smallButton`, `withTip`, `tipButton`, `fadeEdges`, `mix`, `plural`… |
| `icons.go` | the icon-font mechanism is shared; each app's set of icons stays its own |

The window frame (phase 4):

| Piece | vedit | vedsql | Shared part |
|---|---|---|---|
| Tab bar (`tabs.go`) | 531 lines | 488 | same functions in both (`Tabs`, pin, drag, close others, step, overflow menu and faded edges, `layoutTab`). Hooks: a tab's colour (vedit: git status), an extra label (vedsql: the connection), the slot at the end (run buttons, preview button), "no tab is showing" (vedit's settings / changes / search views) |
| Bottom panel header (`layoutBottomSwitch`) | TERMINAL \| DEBUG (`debug_view.go`) | RESULTS \| MESSAGES (`ui.go`) | the same code: a switch with titles, the active one, one shown in red after a failure. The panels under it stay in the apps |
| Status bar (`layoutStatus`, `statusItem`) | groups, clickable items | groups | 77 lines, ~30 differ: the bar draws groups of items separated by rules; the app supplies the groups |
| Context menu (`contextmenu.go`) | | | `menuItem`, `contextMenu`, `pointerTracker`, `openMenu`, `layoutMenu`, `copyText` / `flushClipboard`; the item lists (file, tab, editor menus) stay in the apps |
| Modal dialog frame | about, commit | about, connect, table, export | backdrop, centred box, title, buttons, ⎋ closes |
| About dialog (`about.go`) | | | ~20 lines differ: name, repo URL, version string, licence texts as parameters |
| Run buttons (`runbar.go`) | run, debug, test | run, cancel | the button row with tips; the actions stay in the apps |
| Side panel | file browser (`filebrowser.go`) | connections tree (`connections.go`) | the frame (header, split, focus). Both trees are a list of rows with depth, fold arrows, icons, selection and keys: a shared tree-list widget is possible, but check it once the rest is shared |
| Find bar (`findbar.go`) | | | 14 lines differ (vedit's HTTP pane focus); holds `f.u` |
| EditorView (`editorview.go`) | 1455 lines | 1025 | vedit adds breakpoints, run-test markers, hover, signature help, diagnostics, git changes (`git.LineChange`). Take vedit's, make each extra an optional hook, port vedsql's own fixes after a careful diff |
| Completion popup (`completion.go`) | | | diverged (LSP items vs `sqlcomplete`); share the popup drawing, not the logic |
| Native menu bar (`menu_darwin.go/.m`, `menu.go`) | | | diverged; Objective-C (cgo). Possible later; C symbols would need neutral names |

Only in vedit (for now): the terminal (`terminal/` package, which
uses `charmbracelet/x/vt` and `creack/pty`, plus `ui/terminal_view.go`,
`ui/ui_terminal.go`). vedsql had a copy and removed it on 2026-12-13 (not
wanted in an SQL editor). It's self-contained enough to move as an
optional `terminal` package that only vedit imports (Go links only what
is imported), but that only pays off if another app wants a terminal;
see the open choices. The bottom panel's frame is shared either way.

### Tooling

- `cmd/mknotices`: 8 lines differ (names). Could become
  `go run github.com/vkolev/vedcommon/cmd/mknotices` with flags.
- `version_test.go`: identical. `make-changelog.sh`: 13 lines differ;
  `notarize.sh`, `make-dmg.sh`, `make-app.sh`, `.githooks/pre-push`:
  similar but app-specific. Shell scripts can't be `go install`ed;
  leave them in the apps unless a `cmd/` tool replaces them.
- `cmd/mkicon`: app-specific (different icons); stays.

### Stays in the apps

- vedit: `lsp`, `dap`, `git`, `acp`, `terminal`, `vehttp`, `project`,
  `runconf`, `maven`, `jdk`, `springinit`, `session`, `shellenv`,
  `tools`, `askpass`, `cli`, the HTTP highlighter, `config.Config`.
- vedsql: `db`, `sqlcomplete`, `sqllex`, `diagram`, connections,
  `config.Config`, `config/connections.go`.

## Open choices (to decide before phase 1)

1. Parameters: a small `App` value set once at start (`Name`,
   `ConfigEnv`, `DefaultTheme`…) that packages read, or explicit
   arguments / options per package. Leaning: explicit, per package,
   with package-level setters where a value is needed deep down (as
   `syntax.SetGrammarDir` already does).
2. `config` in vedcommon: one package `settings` (dir, TOML editing,
   keymap file) plus one `theme`, or keep the name `config` (clashes
   with each app's own `config` package in imports).
3. The drawing packages: one package (`gui`?) or several (`gui/palette`,
   `gui/editorview`…). One is simpler while the API settles.
4. Whether shell scripts and `mknotices` move at all.
5. The terminal: stays in vedit (leaning), or moves as an optional
   package for a future app or for vedsql if it gets one back.
6. A shared tree-list widget for the side panels, or each app keeps
   its own tree.
