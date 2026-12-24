# Markdown wiki

This wiki is the team reference for writing Markdown: how to create files, the syntax, the conventions we follow, and how the result is rendered.

## What Markdown is

You already format plain text without thinking about it. In an email or a chat message you might put `*stars*` around a word for emphasis, or start lines with `-` to make a list. **Markdown** turns those habits into rules. You write a plain-text file using a few punctuation conventions, and a program called a **renderer** (GitHub, a documentation site, an editor preview) converts it into a formatted web page, which means HTML.

## What problem it solves

Web pages are written in HTML, which buries the words in tags. The same short note in both:

```html
<h2>Setup</h2>
<p>Run the installer, then <strong>restart</strong> your machine.</p>
<ul>
  <li>Windows 10 or later</li>
  <li>4 GB of RAM</li>
</ul>
```

```markdown
## Setup

Run the installer, then **restart** your machine.

- Windows 10 or later
- 4 GB of RAM
```

Both produce the same page. The Markdown version is shorter, faster to type, and reads well even if it is never rendered. Because it is plain text, it also works well in Git: changes show up as clean, line-by-line diffs.

## Why it was created

John Gruber created Markdown in 2004, with input from Aaron Swartz. The goal was a format that is easy to read and write as plain text, and that converts to valid HTML. The original description left many edge cases open, so different tools rendered the same file differently. **CommonMark** was written later as a precise specification of the core syntax. **GitHub Flavored Markdown (GFM)** is CommonMark plus extras such as tables and task lists. This wiki targets CommonMark plus GFM, because almost every current tool renders them.

## A first example

```markdown
# Release notes

Version 2.0 adds **dark mode** and fixes a crash on startup.

- See the [full changelog](CHANGELOG.md)
- Report problems in the issue tracker
```

Line by line:

- `# Release notes`: a `#` and a space make a heading. One `#` is the page title; `##` is a section under it.
- The blank lines separate blocks. Without them, the lines would run together into one paragraph.
- `**dark mode**`: two asterisks on each side make the text bold.
- `- See the ...`: a hyphen and a space start a bullet list item.
- `[full changelog](CHANGELOG.md)`: the text in square brackets is what readers click, and the path in parentheses is where the link goes.

Rendered, this shows a large title, a paragraph with "dark mode" in bold, and a two-item bullet list with a link in the first item.

## Where to start

Read the core pages in order the first time. After that, use the [quick reference](#quick-reference) below and jump to a page when you need detail. The optional pages cover specific needs; read them when they come up.

| Page | What it covers | Read |
| --- | --- | --- |
| [Creating files](docs/01-creating-files.md) | File naming, encoding, front matter, folder layout, editors | Core |
| [Syntax basics](docs/02-syntax-basics.md) | Paragraphs, headings, emphasis, lists, links, images, code, escaping, HTML tags, comments | Core |
| [Extended syntax](docs/03-extended-syntax.md) | Tables, task lists, footnotes, alerts, Mermaid, math, anchors, tables of contents, dialects | Core |
| [Diagrams and media](docs/04-diagrams-and-media.md) | Mermaid diagram examples, animated GIF/SVG, video, maps and 3D models | Optional |
| [Best practices](docs/05-best-practices.md) | Style rules, whitespace, diffs, accessibility, linting, checklist | Core |
| [Styling and rendering](docs/06-styling-and-rendering.md) | Renderers, CSS, in-file styling, highlighting, wiki conventions, export | Optional |
| [Templates](docs/07-templates.md) | Starter files: README, how-to, reference, changelog, notes | Optional |
| [Troubleshooting](docs/08-troubleshooting.md) | Common rendering problems and how to fix them | Core |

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
