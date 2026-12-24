# Markdown wiki

## Welcome

This wiki is the team reference for writing Markdown: how to create files, the syntax, the conventions we follow, and how output gets styled. It targets **CommonMark** plus **GitHub Flavored Markdown (GFM)**, the two dialects most tools render.

Read it top to bottom once if you are new to Markdown. After that, use the cheat sheet below and jump to a page when you need detail.

## Pages

| Page | What it covers |
| --- | --- |
| [Creating files](docs/01-creating-files.md) | File naming, encoding, front matter, folder layout, editors |
| [Syntax basics](docs/02-syntax-basics.md) | Paragraphs, headings, emphasis, lists, links, images, code, escaping, HTML tags, comments |
| [Extended syntax](docs/03-extended-syntax.md) | Tables, task lists, footnotes, alerts, Mermaid, math, anchors, tables of contents, dialects |
| [Diagrams and media](docs/04-diagrams-and-media.md) | Mermaid diagram examples, animated GIF/SVG, video, maps and 3D models |
| [Best practices](docs/05-best-practices.md) | Style rules, whitespace, diffs, accessibility, linting, checklist |
| [Styling and rendering](docs/06-styling-and-rendering.md) | Renderers, CSS, in-file styling, highlighting, wiki conventions, export |
| [Templates](docs/07-templates.md) | Starter files: README, how-to, reference, changelog, notes |
| [Troubleshooting](docs/08-troubleshooting.md) | Common rendering problems and how to fix them |

## Quick reference

The syntax you will use 90% of the time. Elements marked GFM need a GitHub Flavored Markdown renderer.

| Element | Syntax | Dialect |
| --- | --- | --- |
| Heading | `# H1` … `###### H6` | CommonMark |
| Bold | `**bold**` | CommonMark |
| Italic | `*italic*` | CommonMark |
| Inline code | `` `code` `` | CommonMark |
| Link | `[text](https://example.com)` | CommonMark |
| Image | `![alt text](path/to/image.png)` | CommonMark |
| Bullet list | `- item` | CommonMark |
| Numbered list | `1. item` | CommonMark |
| Blockquote | `> quoted text` | CommonMark |
| Code block | three backticks + language, then code, then three backticks | CommonMark |
| Horizontal rule | `---` | CommonMark |
| Strikethrough | `~~text~~` | GFM |
| Table | `\| A \| B \|` + `\| --- \| --- \|` | GFM |
| Task list | `- [ ] todo` / `- [x] done` | GFM |
| Footnote | `text[^1]` + `[^1]: note` | GFM (GitHub) |
| Alert | `> [!NOTE]` | GFM (GitHub) |
| Diagram | three backticks + `mermaid`, then diagram source, then three backticks | Extension (GitHub, GitLab) |
