# Syntax basics

[← Markdown wiki](../README.md) | [Previous: Creating Markdown files](01-creating-files.md) | [Next: Extended syntax →](03-extended-syntax.md)

These are the CommonMark elements every renderer supports. Each one shows the source to type and a note on how it behaves.

## Paragraphs and line breaks

Separate paragraphs with one blank line. A single line break inside a paragraph is ignored and joined into one line.

To force a line break without a new paragraph, end the line with a backslash `\` (preferred) or two trailing spaces (invisible and easy to lose).

```markdown
First paragraph.

Second paragraph, line one\
line two of the same paragraph.
```

## Headings

Use `#` through `######` followed by a space. Always put a blank line before and after a heading.

```markdown
# Page title (H1, once per file)

## Section (H2)

### Subsection (H3)
```

The underline style (`===` or `---` under a line of text) also works, but only for H1 and H2, and a `---` underline is easy to mistake for a horizontal rule. Prefer `#`.

## Emphasis

| Result | Syntax | Note |
| --- | --- | --- |
| **Bold** | `**text**` | Prefer asterisks over `__text__` |
| *Italic* | `*text*` | Prefer asterisks over `_text_` |
| ***Bold italic*** | `***text***` | Use sparingly |

Underscores do not work inside words (`snake_case_name` stays plain), which is why asterisks are the safer default.

## Lists

Unordered lists use `-`, `*` or `+`; pick `-` and stick with it. Ordered lists use a number and a period.

```markdown
- Apples
- Oranges
  - Blood oranges
  - Navel oranges

1. Install
2. Configure
3. Run
```

- Indent nested items so they line up under the parent’s text: 2 spaces under `- `, 3 under `1. `. CommonMark decides what belongs to a list item by where the item’s text starts, so lining up with it is always correct. Many renderers also accept 4 spaces, but the markdownlint default (rule MD007) expects 2 for bullets.
- Ordered lists start at the first number you write. Writing `1.` on every line is valid and keeps diffs small when you reorder.
- To put a paragraph or code block inside a list item, indent it to the same level as the item’s text.

## Links

```markdown
[Inline link](https://commonmark.org)
[Link with title](https://commonmark.org "CommonMark spec")
[Relative link to another page](../guides/style.md)
[Link to a heading](#code-blocks)
<https://example.com>

[Reference-style link][spec]

[spec]: https://spec.commonmark.org
```

Reference-style links keep long URLs out of paragraphs; put the definitions at the end of the section or file.

## Images

Same as a link with a leading `!`. The text in brackets is the alt text read by screen readers.

```markdown
![Architecture diagram showing the API and database](images/architecture.png)
```

Standard Markdown has no size option. Use an HTML `<img>` tag when you need a width: `<img src="logo.png" alt="Logo" width="200">`.

Animated GIFs and SVGs use the same syntax. For animation, video and diagrams, see [Diagrams and media](04-diagrams-and-media.md).

## Blockquotes

Start each line with `>`. Quotes can nest (`>>`) and can contain other Markdown.

```markdown
> Markdown is intended to be as easy-to-read and easy-to-write as is feasible.
>
> — John Gruber
```

## Code

Wrap inline code in single backticks: `` `npm install` ``. If the code itself contains a backtick, wrap it in double backticks with spaces: ``` `` `code` `` ```.

For blocks, use a fenced code block with a language name so the renderer highlights syntax:

````markdown
```bash
npm install
npm run build
```
````

Common language tags: `bash`, `json`, `yaml`, `python`, `javascript`, `typescript`, `html`, `css`, `sql`, `diff`, `text`. To show a fence inside a fence, make the outer fence longer (four backticks).

## Horizontal rules

Three or more `-`, `*` or `_` on their own line. Put a blank line above `---`, or it turns the previous line into an H2.

## Escaping characters

Put a backslash before a character to show it literally instead of as formatting:

```markdown
\*not italic\*   \# not a heading   1\. not a list
```

Characters you can escape: ``\ ` * _ { } [ ] ( ) # + - . ! | < >``.

## HTML in Markdown

**Prefer Markdown syntax over HTML.** HTML tags clutter the plain-text source, are stripped or ignored by some renderers, and don’t convert cleanly to other formats such as PDF or Word. Use a tag only when Markdown has no equivalent, and keep it simple.

Most renderers pass simple HTML through, but GitHub and many other hosts strip `<script>`, `<style>`, `<iframe>`, and inline `style` and `class` attributes.

### Tags with a Markdown equivalent: use the Markdown instead

| Tag | Effect | Use instead |
| --- | --- | --- |
| `<b>`, `<strong>` | Bold | `**text**` |
| `<i>`, `<em>` | Italic | `*text*` |
| `<code>` | Inline code | `` `text` `` |
| `<s>`, `<del>` | Strikethrough | `~~text~~` (GFM) |
| `<a href="…">` | Link | `[text](url)` |
| `<img src="…">` | Image | `![alt](url)` (keep `<img>` only to set a width) |
| `<br>` | Line break | Trailing `\` (keep `<br>` inside table cells) |
| `<hr>` | Horizontal rule | `---` |
| `<h1>`–`<h6>` | Headings | `#` … `######` |

### Tags with no Markdown equivalent: acceptable when needed

| Tag | Effect | Example |
| --- | --- | --- |
| `<kbd>` | Keyboard key | `<kbd>Ctrl</kbd> + <kbd>S</kbd>` |
| `<sub>`, `<sup>` | Subscript, superscript | `H<sub>2</sub>O`, `x<sup>2</sup>` |
| `<details>`, `<summary>` | Collapsible section | See [Extended syntax](03-extended-syntax.md#collapsible-sections) |
| `<u>` | Underline | `<u>text</u>`: avoid, readers mistake underlines for links |
| `<mark>` | Highlight | `<mark>text</mark>`: not rendered everywhere |
| `<abbr>` | Abbreviation with hover text | `<abbr title="HyperText Markup Language">HTML</abbr>` |

Rules when you do use HTML:

- Leave a blank line between an HTML block and the Markdown around it, or the Markdown inside may not render.
- Markdown is not parsed inside an inline HTML tag on most renderers: `<b>**x**</b>` shows the asterisks.
- Close every tag you open.

## Comments

HTML comments are hidden in the rendered page. Use them for notes to yourself, TODOs, or to switch off a section temporarily.

```markdown
<!-- TODO: add screenshot of the settings page -->

<!--
This whole block is hidden.
-->
```

Comments are still visible to anyone who reads the source, so never put secrets in them.

---

[← Markdown wiki](../README.md) | [Previous: Creating Markdown files](01-creating-files.md) | [Next: Extended syntax →](03-extended-syntax.md)
