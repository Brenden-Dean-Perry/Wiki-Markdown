# Creating Markdown files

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

- Save as **UTF-8 without BOM** so emoji, accented letters and symbols render correctly.
- Use **LF** line endings. On Windows, set `core.autocrlf` in Git or add a `.gitattributes` line: `*.md text eol=lf`.
- End every file with a single newline.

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

One topic per file, grouped into folders, with an index page per folder.

```text
docs/
├── README.md            # wiki home and table of contents
├── getting-started/
│   ├── README.md
│   └── installation.md
├── guides/
│   └── writing-style.md
└── assets/
    └── images/
```

- Store images in an `assets/images/` folder and link them with relative paths.
- Link between pages with relative paths, e.g. `[Installation](getting-started/installation.md)`.

## Editors and preview

| Editor | Preview | Notes |
| --- | --- | --- |
| VS Code | Built in (`Ctrl+Shift+V` / `Cmd+Shift+V`) | Add the markdownlint extension |
| Obsidian | Live | Good for personal notes and linked wikis |
| Typora | WYSIWYG | Hides syntax while you type |
| GitHub web editor | Preview tab | Renders exactly as GitHub will |
| Any plain text editor | None | Works, but preview elsewhere before publishing |

---

[← Back to wiki home](../README.md)
