# Best practices

[← Markdown wiki](../README.md) | [Previous: Diagrams and media](04-diagrams-and-media.md) | [Next: Styling and rendering →](06-styling-and-rendering.md)

Write Markdown that reads cleanly as plain text, renders the same everywhere, and produces small, reviewable diffs. These rules match the defaults of the markdownlint linter, so most can be checked automatically.

## Structure

- **One H1 per file**, on the first content line, matching the file’s purpose.
- **Don’t skip heading levels.** Go `##` → `###`, never `##` → `####`.
- **Keep headings unique** within a file so anchor links are unambiguous.
- **No trailing punctuation** in headings (no `:` or `.`).
- **Lead with the point.** Open each page with a one-paragraph summary of what the reader will get.
- **Split long pages.** If a page needs a table of contents to navigate, consider splitting it into several pages.

## Consistent syntax

Markdown often offers two or three ways to write the same thing. Pick one style for each element and use it everywhere, so files look alike and a linter can check them.

| Element | Use | Instead of | Why |
| --- | --- | --- | --- |
| Headings | `## Heading` (**ATX** style: leading `#` marks) | Text underlined with `===` or `---` (**setext** style) | Setext covers only two levels, and a `---` underline is easy to confuse with a horizontal rule |
| Bullets | `-` | `*` or `+` | Mixing markers in one list starts a new list in CommonMark; `*` also looks like emphasis |
| Bold | `**text**` | `__text__` | Underscores don't work inside words |
| Italic | `*text*` | `_text_` | Same reason as bold |
| Code blocks | Fenced with a language tag | Indented by 4 spaces | An indented block can't take a language tag for highlighting, and inside a list its indentation is ambiguous |
| Horizontal rule | `---` | `***`, `___` | One style is easier to search for and lint |
| Line break | Trailing `\` | Two trailing spaces | Trailing spaces are invisible, and editors often trim them on save |

## Whitespace

- Blank line before and after every heading, list, code block, table and blockquote.
- Never more than one consecutive blank line.
- No trailing spaces (except the line-break case you have chosen not to use).
- Use spaces, not tabs, for indentation.
- End the file with exactly one newline.

## Line length and diffs

Git diffs work line by line, so long paragraphs on one line make changes hard to review. Pick one approach per repository:

| Approach | How | Trade-off |
| --- | --- | --- |
| Semantic line breaks | New line after each sentence or clause | Cleanest diffs; source looks ragged |
| Hard wrap | Wrap at 80–100 characters | Tidy source; rewrapping touches many lines |
| No wrap | One line per paragraph | Easiest to write; noisy diffs |

Semantic line breaks are the recommended default for docs in Git.

## Links and images

- Use **descriptive link text**: `[installation guide](install.md)`, not `[click here](install.md)`.
- Prefer **relative links** between pages in the same repo so they survive forks, branches and renames of the host.
- Write **alt text for every image** that says what the image shows; use `![]()` with empty alt only for purely decorative images.
- Keep images small (compress PNGs, prefer SVG for diagrams) and store them next to the docs, not on external hosts that can disappear.
- Check for broken links in CI with a link checker such as lychee or markdown-link-check.

## Code blocks

- Always add a language tag (`bash`, `json`, `text`…).
- Don’t include the shell prompt (`$`) in commands meant to be copied; show output in a separate block.
- Keep examples runnable and minimal. Mark placeholders clearly, e.g. `<your-api-key>`.

## Writing style

- Short sentences and short paragraphs (three sentences or fewer).
- Use lists for parallel items and numbered lists for steps in order.
- Use tables to compare items across the same attributes.
- Bold sparingly, for terms a skimming reader must not miss. Don’t use bold as a heading.
- Spell out acronyms on first use.

## Accessibility

- Heading levels describe structure, not visual size; screen readers navigate by them.
- Never rely on emoji or colour alone to carry meaning.
- Give tables a header row.
- Link text must make sense out of context.

## Linting and formatting tools

| Tool | What it does | Setup |
| --- | --- | --- |
| markdownlint (VS Code extension / `markdownlint-cli2`) | Flags style rule violations (rules MD001, MD013, …) | Add a `.markdownlint.jsonc` to the repo root |
| Prettier | Reformats Markdown consistently | `prettier --write "**/*.md"` |
| Vale | Checks prose style and terminology | Add a `.vale.ini` and a style package |
| lychee / markdown-link-check | Finds broken links | Run in CI on every pull request |

A starting `.markdownlint.jsonc`:

```json
{
  "default": true,
  "MD013": false,
  "MD033": {
    "allowed_elements": [
      "details", "summary", "kbd", "br", "img", "sub", "sup",
      "abbr", "p", "picture", "source", "video", "a"
    ]
  }
}
```

`MD013` (line length) is off so semantic line breaks or no-wrap both pass; `MD033` allows only the HTML tags this wiki recommends somewhere: collapsible sections, keys, line breaks in tables, sized or centered images, sub- and superscript, abbreviations, light and dark images, and video (`a` is for the fallback link inside `<video>`).

## Pre-publish checklist

- [ ] One H1 title, headings in order, no skipped levels
- [ ] Summary paragraph under the title
- [ ] Every code block has a language tag
- [ ] Every image has alt text
- [ ] All links work and use descriptive text
- [ ] Linter passes with no warnings
- [ ] Previewed in the target renderer

---

[← Markdown wiki](../README.md) | [Previous: Diagrams and media](04-diagrams-and-media.md) | [Next: Styling and rendering →](06-styling-and-rendering.md)
