# Creating Markdown files

[← Markdown wiki](../README.md) | [Next: Syntax basics →](02-syntax-basics.md)

A Markdown file is a plain-text file saved with UTF-8 encoding and a `.md` extension. Any text editor can create one; the renderer (GitHub, a static site generator, a docs tool) turns it into HTML.

## File naming

| Rule | Good | Avoid |
| --- | --- | --- |
| Use the `.md` extension (not `.markdown` or `.txt`) | `setup-guide.md` | `setup-guide.markdown` |
| Lowercase words joined by hyphens | `api-reference.md` | `API Reference.md` |
| No spaces or special characters | `release-notes-2026.md` | `release notes (final).md` |
| Keep names short and descriptive | `deploy.md` | `how-to-deploy-the-app-to-production.md` |
| Reserved names stay uppercase | `README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `LICENSE.md` | `readme.md` |

## Encoding and line endings

- Save as **UTF-8 without BOM**. UTF-8 makes emoji, accented letters and symbols render correctly. A **BOM** (byte order mark) is an invisible marker some Windows editors add to the start of a file; tools that expect front matter or an H1 on the first line can miss it, and some renderers show it as stray characters.
- Use **LF** line endings. Windows editors default to **CRLF** (two characters at each line end) while macOS and Linux use **LF** (one). If contributors mix them, Git diffs show every line as changed. Add a `.gitattributes` file to the repository root so Git stores and checks out `.md` files with LF for everyone:

  ```text
  *.md text eol=lf
  ```

  Don't rely on `core.autocrlf` for this. It is a per-machine setting, and on Windows `core.autocrlf=true` converts files to CRLF on checkout, the opposite of what you want.
- End every file with a single newline. Many tools expect it, and a missing one shows up as a "No newline at end of file" line in diffs.

## Starting a new file

1. Create the file with the right name and extension.
2. Add front matter if your tool needs it (see below).
3. Write exactly one `#` H1 title on the first content line.
4. Add a one-paragraph summary under the title.
5. Build the body with `##` sections.
6. Preview before committing.

## Front matter

Static site generators (Jekyll, Hugo, Docusaurus, MkDocs) read a YAML block at the very top of the file for metadata. It must be the first thing in the file, fenced by `---` lines.

```markdown
---
title: Setup guide
description: Install and configure the CLI
author: Docs team
date: 2026-12-20
tags: [setup, cli]
---

# Setup guide
```

Plain GitHub rendering shows front matter as a small table, so leave it out of files that are only read on GitHub.

## Folder layout for a wiki

This wiki uses the layout we follow for every topic wiki: a `README.md` home page, numbered pages in `docs/`, and images in `images/`.

```text
topic-name/
├── README.md                # home page: intro and links to every page
├── docs/
│   ├── 01-first-page.md
│   ├── 02-second-page.md
│   └── 03-third-page.md
└── images/
    └── architecture.png
```

- **Name the home page `README.md`.** GitHub shows a folder's `README.md` automatically when someone opens the folder.
- **Number pages in reading order** with two digits (`01-`, `02-` … `10-`). Two digits keep `10` sorting after `09` instead of after `01`. When you add, remove or reorder a page, renumber the files and update every link to them.
- **Store images in `images/`** and link them with relative paths: `images/architecture.png` from the README, `../images/architecture.png` from a page in `docs/`.
- **Link between pages with relative paths** that include `.md`, e.g. `[Syntax basics](02-syntax-basics.md)`. Relative links keep working in forks, on other branches and in local previews.
- **Start each page in `docs/` with a navigation line** linking back to the home page and to the previous and next pages:

  ```markdown
  [← Topic wiki](../README.md) | [Previous: First page](01-first-page.md) | [Next: Third page →](03-third-page.md)
  ```

A small topic can be a single `README.md`; split into pages once it gets long.

## Editors and preview

| Editor | Preview | Notes |
| --- | --- | --- |
| VS Code | Built in (`Ctrl+Shift+V` / `Cmd+Shift+V`) | Add the markdownlint extension |
| Obsidian | Live | Good for personal notes and linked wikis |
| Typora | WYSIWYG | Hides syntax while you type |
| GitHub web editor | Preview tab | Renders exactly as GitHub will |
| Any plain text editor | None | Works, but preview elsewhere before publishing |

---

[← Markdown wiki](../README.md) | [Next: Syntax basics →](02-syntax-basics.md)
