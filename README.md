# vedcommon

Shared Go packages for two keyboard-driven macOS editors written with
[Gio](https://gioui.org): **vedit** (a code editor) and **vedsql** (an
SQL editor). It holds the text buffer (a piece table), the document
model (selections, undo), tree-sitter syntax highlighting, encodings,
themes and settings files, and later the editor view and its widgets.

```sh
go get github.com/vkolev/vedcommon@latest
```

The API follows what the two editors need and may change between minor
versions until 1.0.

## License

MIT. The embedded OpenMono font is under the SIL Open Font License
(`fonts/openmono/OFL.txt`); the tree-sitter queries keep their upstream
notices (`syntax/queries/NOTICE.md`).
