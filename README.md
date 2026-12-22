# mide-ext-markdown

Markdown: coloring, a rendered preview, the language server and format. A [mide](https://github.com/briar-systems/mide) extension.

It may start: marksman, prettier. mide names these when it asks before installing.

## Preview

"Markdown: Preview" opens the document being worked on rendered, in a view beside it, and follows it as it is edited: headings, emphasis, code, links with their targets, quotes, lists and tasks to any depth, rules, tables laid out to the view's width, and fenced code colored by its language as mide colors it. An image shows as its alt text and path. Everything is set again as the view is resized.

It needs mide 0.12.0 or later.

## Installing

From the Extensions panel in mide (`Extensions: Show`).

## Checking

`test/` holds coloring samples. Beside each sample, its `.paint` file puts a letter under every byte for the class it is colored as. `mide ext paint . test/<sample>` must print the same.

The preview's parsing and layout live in `md/`. `mide ext run test/unit/all.mevl` runs their unit tests, and `mide ext test .` plays `test/*.test` against the `.out` beside each.

## License

MIT, see `LICENSE`.
