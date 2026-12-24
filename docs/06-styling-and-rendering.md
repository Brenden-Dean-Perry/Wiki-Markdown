# Styling and rendering

[← Markdown wiki](../README.md) | [Previous: Best practices](05-best-practices.md) | [Next: Templates →](07-templates.md)

Markdown describes structure; the renderer and its CSS decide how it looks. Control style through the renderer’s theme or a stylesheet, not by adding HTML and inline styles to your files.

## How rendering works

1. You write `.md` source.
2. A parser (markdown-it, remark, CommonMark.js, Python-Markdown, goldmark) converts it to HTML.
3. A theme or stylesheet styles that HTML.
4. The page is shown on GitHub, a docs site, an editor preview or a PDF.

Because each step can differ, the same file can look different on different platforms. Preview in the renderer your readers will actually use.

## Styling by platform

| Platform | What you can change | How |
| --- | --- | --- |
| GitHub / GitLab | Nothing beyond Markdown and allowed HTML | Use alerts, tables, `<details>`, images |
| MkDocs (Material theme) | Colours, fonts, layout, admonitions | `mkdocs.yml` theme settings + `extra_css` |
| Docusaurus | Full theme, components (MDX) | `src/css/custom.css`, swizzled components |
| Hugo / Jekyll | Full theme | Theme templates and SCSS |
| VS Code preview | Preview look only | `markdown.styles` setting pointing to a CSS file |
| Obsidian | Notes look | CSS snippets and themes |
| Pandoc (PDF, DOCX, HTML) | Output look | `--css`, `--reference-doc`, LaTeX templates |

## Custom CSS for rendered Markdown

When you control the stylesheet, target the HTML elements Markdown produces. A readable baseline:

```css
.markdown-body {
  max-width: 72ch;            /* comfortable line length */
  margin: 0 auto;
  font: 16px/1.6 system-ui, sans-serif;
  color: #1f2328;
}
.markdown-body h1, .markdown-body h2 {
  border-bottom: 1px solid #d0d7de;
  padding-bottom: 0.3em;
}
.markdown-body code {
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  background: #f6f8fa;
  padding: 0.2em 0.4em;
  border-radius: 4px;
}
.markdown-body pre {
  background: #f6f8fa;
  padding: 1em;
  overflow-x: auto;
}
.markdown-body table { border-collapse: collapse; }
.markdown-body th, .markdown-body td {
  border: 1px solid #d0d7de;
  padding: 6px 13px;
}
.markdown-body blockquote {
  border-left: 4px solid #d0d7de;
  color: #59636e;
  padding: 0 1em;
  margin: 0;
}
```

GitHub’s own stylesheet is published as the `github-markdown-css` package if you want your site to match GitHub.

## Styling inside a Markdown file

When you can’t change the stylesheet, these are the safe options:

| Need | Do this | Avoid |
| --- | --- | --- |
| Draw attention | An alert (`> [!NOTE]`) or bold lead-in | Coloured text, all caps |
| Size an image | `<img src="x.png" alt="..." width="400">` | Huge source images |
| Center an image or text | `<p align="center">...</p>` (works on GitHub) | `style="text-align:center"` (stripped) |
| Show keyboard keys | `<kbd>Ctrl</kbd> + <kbd>C</kbd>` | Bold or code for keys |
| Hide long content | `<details>` | Very long pages |
| Dark and light images | `<picture>` with `prefers-color-scheme` sources, or GitHub’s `#gh-dark-mode-only` URL suffix | One image that vanishes on dark backgrounds |
| Badges | `[![Build](badge-url)](link)` in a README | Rows of decorative badges |

Most hosts strip `<style>`, `<script>`, `<font>`, inline `style` attributes and `class` names, so styling that depends on them breaks silently.

## Syntax highlighting

The language tag on a fenced block picks the highlighter grammar; the theme picks the colours. GitHub uses its own highlighter, MkDocs uses Pygments, Docusaurus uses Prism, and many sites use Shiki or highlight.js. Use `diff` for changes and `text` when no highlighting is wanted.

## Visual conventions for this wiki

- Page titles in sentence case: “Setting up the CLI”, not “Setting Up The CLI”.
- Product and UI names in **bold**; file names, commands, values and keys in `code`.
- At most two alerts per page, and only NOTE, TIP or WARNING.
- Images no wider than 800 px, with a caption line in italics below when context is needed.
- Tables for comparisons; never a table with a single column.
- No emoji in headings.

## Exporting

| Target | Tool | Example |
| --- | --- | --- |
| PDF | Pandoc, or VS Code “Markdown PDF” extension | `pandoc guide.md -o guide.pdf` |
| Word | Pandoc | `pandoc guide.md -o guide.docx --reference-doc=template.docx` |
| HTML | Pandoc, or any static site generator | `pandoc guide.md -s --css=style.css -o guide.html` |
| Slides | Marp, reveal.js | `marp slides.md -o slides.pdf` |

---

[← Markdown wiki](../README.md) | [Previous: Best practices](05-best-practices.md) | [Next: Templates →](07-templates.md)
