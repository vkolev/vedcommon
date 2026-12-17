# TEMP_TODO

The migration plan: shared code moves from `../vedit` and `../vedsql`
into this module, one phase at a time. Tick items `[x]` when done, with
what was decided (dated). Each phase ends with a tag here and a branch
in each app that switches to it; both apps' full test suites must pass
before the tag is used.

How a package moves (every phase):

1. Diff the two copies; the newest behaviour wins. Port fixes one side
   lacks before moving (a commit in that app, `fix:` if users see it).
2. Copy it here with its tests, replace app names with parameters,
   rewrite imports; `go test -race ./...` here.
3. In each app (branch `chore/vedcommon-<phase>`): delete the package,
   rewrite imports (`gofmt -r` or `sed` on `"vedit/buffer"` →
   `"github.com/vkolev/vedcommon/buffer"`), set the parameters at
   start (`main.go` or `newUI`), `go mod tidy`,
   `go run ./cmd/mknotices`, full tests, build and run the app.
4. Tag here, `GOWORK=off go build ./...` in each app, commit.

## Phase 0: the module

- [x] Empty module `github.com/vkolev/vedcommon`, LICENSE (MIT), README,
      this plan, CLAUDE.md with the inventory (2026-12-17)
- [ ] Decide the open choices in CLAUDE.md
- [ ] Create the GitHub repository, push, `go.work` in `~/adventOfCode`

## Phase 1: leaf packages (no dependencies between them)

- [ ] `charset`, `search`, `fonts` (with `openmono/` and its OFL)
- [ ] `buffer`: temp-file prefix as a parameter
- [ ] A test that no file contains "vedit" or "vedsql"
- [ ] Tag v0.1.0; switch vedit and vedsql

## Phase 2: syntax, editor, themes and settings files

- [ ] `syntax` with `gencatalog`, `catalog_gen.go`, `queries/`; export
      the natives registry; vedit registers its HTTP highlighter
- [ ] `editor`: vedsql's `Title` / `NewUntitled` in; vedit's LSP sync
      out, behind an edit hook (called before each buffer change), with
      `LSPPos` / `LSPOffset` moved into vedit
- [ ] Themes: loading, inheritance, `ParseColor`, the four third-party
      themes; the app passes its default theme, its own themes and
      extra tables (vedit `[terminal]`, vedsql `success`)
- [ ] Settings files: config dir per app, TOML key editing, keymap file
      loading with the app's template
- [ ] Tag v0.2.0; switch vedit and vedsql

## Phase 3: drawing building blocks (Gio)

- [ ] Plan this phase separately: colours as a value instead of
      package globals, which helpers are exported, how widgets that hold
      `*UI` (find bar, keymap reload) get what they need
- [ ] Theme colours and drawing helpers, the icon-font mechanism
- [ ] Commands and key bindings (`commands.go`, `keymap_user.go`)
- [ ] Palette, Resizer, tooltip, wrap, cells
- [ ] Tag v0.3.0; switch vedit and vedsql

## Phase 4: the window frame and the editor

- [ ] Context menu machinery and the modal dialog frame
- [ ] About dialog (name, repo, version, licences as parameters)
- [ ] Tab bar: `Tabs` with hooks for a tab's colour and label, the slot
      at the end, "no tab showing"
- [ ] Bottom panel header switch; status bar groups; run buttons row
- [ ] Find bar
- [ ] EditorView: vedit's, with LSP / debug / git / test markers as
      optional hooks; vedsql's fixes ported first
- [ ] Completion popup drawing
- [ ] Decide: shared tree-list for the side panels; the terminal
- [ ] Tag v0.4.0; switch vedit and vedsql

## Phase 5: tooling (optional)

- [ ] `cmd/mknotices` with flags, run with `go run`
- [ ] Shared release scripts, or leave them in the apps
