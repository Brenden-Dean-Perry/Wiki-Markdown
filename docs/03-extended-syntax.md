# Extended syntax

[← Markdown wiki](../README.md) | [Previous: Syntax basics](02-syntax-basics.md) | [Next: Diagrams and media →](04-diagrams-and-media.md)

These elements come from GitHub Flavored Markdown (GFM) and common extensions. Check that your renderer supports each one before relying on it.

| Feature | GitHub | GitLab | VS Code preview | MkDocs / Docusaurus |
| --- | --- | --- | --- | --- |
| Tables | Yes | Yes | Yes | Yes |
| Task lists | Yes | Yes | Yes | Plugin / Yes |
| Strikethrough | Yes | Yes | Yes | Yes |
| Footnotes | Yes | Yes | Extension | Yes |
| Alerts / admonitions | `> [!NOTE]` | `> [!note]` | Extension | Own syntax |
| Mermaid diagrams | Yes | Yes | Extension | Plugin |
| Math | `$...$` | `$...$` | Yes | Plugin |

## Tables

A header row, a separator row of dashes, then data rows. Colons in the separator set alignment.

```markdown
| Command | Description | Default |
| :------ | :---------: | ------: |
| `init`  | Create repo |    —    |
| `--port`| Server port |   8080  |
```

- `:---` left, `:---:` center, `---:` right (right-align numbers).
- Outer pipes are optional but make tables easier to read; keep them.
- Escape a pipe inside a cell as `\|`.
- Cells hold inline formatting only: no lists, headings or code blocks. Use `<br>` for a line break inside a cell.

## Task lists

```markdown
- [x] Write the draft
- [ ] Get review
- [ ] Publish
```

In GitHub issues and pull requests, readers can tick the boxes directly.

## Strikethrough

`~~deprecated option~~` renders as ~~deprecated option~~. Use it in changelogs or to show removed text.

## Footnotes

```markdown
Markdown was created in 2004.[^gruber]

[^gruber]: John Gruber, Daring Fireball.
```

Footnotes are numbered automatically in order of use, whatever label you give them.

## Alerts (callouts)

GitHub renders five alert types from a blockquote whose first line is a marker:

```markdown
> [!NOTE]
> Useful information readers should know.

> [!TIP]
> Optional advice to do things better.

> [!IMPORTANT]
> Key information needed to succeed.

> [!WARNING]
> Urgent info that needs immediate attention.

> [!CAUTION]
> Risks or negative outcomes of an action.
```

MkDocs (Material) uses `!!! note` and Docusaurus uses `:::note` instead. Use no more than one or two alerts per page, or they lose their effect.

## Collapsible sections

HTML `<details>` works on GitHub and most renderers. Leave a blank line after `</summary>` so Markdown inside is parsed.

```markdown
<details>
<summary>Show full log</summary>

Log contents here, **Markdown** works.

</details>
```

## Diagrams with Mermaid

A fenced block tagged `mermaid` renders as a diagram on GitHub, GitLab and many docs tools.

````markdown
```mermaid
flowchart LR
    A[Write .md] --> B[Lint] --> C[Review] --> D[Publish]
```
````

[Diagrams and media](04-diagrams-and-media.md) has examples of each common diagram type, plus animated images and video.

## Math

GitHub and many tools render LaTeX: `$E = mc^2$` inline, or `$$ ... $$` on its own lines for a display equation.

## Emoji and autolinks

- GitHub converts shortcodes like `:rocket:` to emoji. Paste the Unicode character instead for portability.
- GFM turns bare URLs (`https://example.com`) into links automatically. Other renderers may not, so prefer `<https://example.com>` or `[text](url)`.
- On GitHub, `#123` links to an issue and `@username` mentions a user.

## Heading IDs and anchors

Renderers generate an anchor from each heading: lowercase, spaces to hyphens, punctuation removed. `## Getting Started!` becomes `#getting-started`. Some tools also accept a custom ID: `## Getting started {#start}`.

## Tables of contents

Markdown has no built-in table of contents. Add one to any page with four or more `##` sections.

**By hand:** a list of links to the heading anchors, placed under the summary paragraph.

```markdown
## Contents

- [Installation](#installation)
- [Configuration](#configuration)
  - [Environment variables](#environment-variables)
- [Troubleshooting](#troubleshooting)
```

**Automatically:**

| Where | How |
| --- | --- |
| GitHub | Renders an outline button on every `.md` file; no markup needed |
| VS Code | “Markdown All in One” extension: *Create Table of Contents* command, updates on save |
| MkDocs / Docusaurus | Builds a sidebar TOC from headings; `[TOC]` or `toc` settings control it |
| GitLab, many wikis | Type `[[_TOC_]]` or `[TOC]` on its own line |
| Command line | `markdown-toc -i README.md` or `doctoc README.md` inserts and refreshes a TOC |

Keep a hand-written TOC to `##` and `###` levels; deeper levels make it longer than it is useful.

## Dialect differences

“Markdown” is a family of dialects. Write to CommonMark plus GFM and you will be portable to almost every tool.

| Dialect | Used by | Adds or changes |
| --- | --- | --- |
| Original Markdown (2004) | Legacy tools | Loose spec; edge cases differ between parsers |
| CommonMark | Most modern parsers | Strict, unambiguous spec of the core syntax |
| GitHub Flavored Markdown (GFM) | GitHub, GitLab, VS Code, many editors | CommonMark + tables, task lists, strikethrough, autolinks |
| MultiMarkdown | Some writing apps, Scrivener | Footnotes, citations, metadata, definition lists |
| Markdown Extra | PHP tools | Footnotes, definition lists, `{#id}` attributes |
| Pandoc Markdown | Pandoc | Almost every extension, citations, grid tables |
| MDX | Docusaurus, Next.js | Markdown plus JSX components; HTML comments and loose `<`/`{` characters break it |

Things that differ most often between dialects:

- Whether a list can start without a blank line before it.
- How much indentation nested lists and list-item code blocks need.
- Whether bare URLs become links.
- Whether raw HTML is allowed, and which tags survive.
- Footnote, alert and math syntax.

---

[← Markdown wiki](../README.md) | [Previous: Syntax basics](02-syntax-basics.md) | [Next: Diagrams and media →](04-diagrams-and-media.md)
