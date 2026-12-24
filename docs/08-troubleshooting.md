# Troubleshooting

[← Markdown wiki](../README.md) | [Previous: Templates](07-templates.md)

Most rendering problems come from a missing blank line, wrong indentation, or a character Markdown treats as syntax. Find the symptom below; the fix is usually one keystroke.

| Symptom | Cause | Fix |
| --- | --- | --- |
| A line of text turned into a big heading | `---` directly under a line of text makes it a setext H2 | Put a blank line above `---` |
| List, table or heading shows as plain text | No blank line before it | Add a blank line before the block |
| `#Heading` shows as plain text | No space after `#` | Write `# Heading` |
| Table shows as raw pipes | Missing separator row, or no blank line above | Add `\| --- \| --- \|` and a blank line before the table |
| Table columns misaligned or cut short | Unescaped `\|` inside a cell | Escape it as `\|` or wrap in backticks |
| Numbered list restarts at 1 | A paragraph or code block between items is not indented | Indent the content to the list item’s text |
| Nested list shows flat | Not enough indentation | Indent child items to line up with the parent’s text (2–4 spaces) |
| Code block inside a list breaks the list | Fence not indented to the list level | Indent the whole fenced block to match the item text |
| Words partly italic, e.g. in `file_name_here` | Underscores or asterisks read as emphasis | Wrap in backticks, or escape with `\_` |
| Line breaks ignored | Single newlines join into one paragraph | Blank line for a new paragraph, trailing `\` for a break |
| Unwanted line break | Two trailing spaces left on the line | Remove trailing whitespace (enable trim-on-save) |
| Link shows as `[text](url)` | Space between `]` and `(`, or unescaped `)` in the URL | Remove the space; encode `)` as `%29` or use `<url>` |
| Link to a heading goes nowhere | Anchor doesn’t match the generated ID | Use lowercase, hyphens for spaces, no punctuation |
| Image doesn’t appear | Wrong relative path or case-sensitive file name | Check the path from the current file and exact letter case |
| Markdown inside HTML shows raw | Renderer doesn’t parse Markdown inside HTML blocks | Leave blank lines inside the HTML block, or use HTML inside it |
| Text between `<` and `>` disappears | Treated as an HTML tag | Escape as `\<` or wrap in backticks |
| Characters show as `â€™` or `�` | File not saved as UTF-8 | Re-save as UTF-8 without BOM |
| Front matter appears on the page | Not the first thing in the file, or the host ignores it | Move it to line 1, or remove it for GitHub-only files |
| Looks right in the editor, wrong on the site | Editor and site use different dialects | Preview in the target renderer; stick to CommonMark + GFM |

## Debugging steps

1. Run the linter; most of the problems above are flagged automatically.
2. Paste the snippet into the [CommonMark dingus](https://spec.commonmark.org/dingus/) to see how a strict parser reads it.
3. Cut the problem down to the smallest snippet that still breaks.
4. Check for invisible characters: show whitespace in your editor (VS Code: *Toggle Render Whitespace*).
5. Compare against the target renderer’s docs for its dialect quirks.

---

[← Markdown wiki](../README.md) | [Previous: Templates](07-templates.md)
