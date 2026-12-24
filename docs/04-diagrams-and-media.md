# Diagrams and media

[← Markdown wiki](../README.md) | [Previous: Extended syntax](03-extended-syntax.md) | [Next: Best practices →](05-best-practices.md)

Markdown itself only knows text, links and still images. Everything on this page — diagrams, animations and video — comes from renderer features layered on top, so support varies more than for the syntax on earlier pages. Each section says where it works.

## Contents

- [Mermaid diagrams](#mermaid-diagrams)
- [Mermaid examples](#mermaid-examples)
- [Mermaid tips and pitfalls](#mermaid-tips-and-pitfalls)
- [Animated images: GIF, APNG, WebP and SVG](#animated-images-gif-apng-webp-and-svg)
- [Animated SVG](#animated-svg)
- [Video](#video)
- [Maps and 3D models](#maps-and-3d-models)
- [Choosing a format](#choosing-a-format)
- [Accessibility](#accessibility)

## Mermaid diagrams

**Mermaid** is a text-based diagram language. You describe the diagram in a fenced code block tagged `mermaid`, and the renderer draws it as an SVG image when the page loads. Think of it as Markdown for diagrams: the source stays readable and diffable, and you never have to re-export a picture after a change.

| Renderer | Mermaid support |
| --- | --- |
| GitHub (files, wikis, issues, pull requests, discussions) | Built in |
| GitLab | Built in |
| VS Code preview | Extension (for example **Markdown Preview Mermaid Support**) |
| MkDocs Material | Built in via `pymdownx.superfences` custom fence |
| Docusaurus | `@docusaurus/theme-mermaid` |
| Obsidian | Built in |
| Plain CommonMark renderers, npm/PyPI package pages | Not supported: shows as a code block |

Every diagram starts with a keyword naming its type (`flowchart`, `sequenceDiagram`, `classDiagram`, and so on). The lines after it describe the nodes and the connections between them.

Each example below shows the source first, then the rendered diagram. If you are reading this in a renderer without Mermaid, the second block shows as code too.

## Mermaid examples

### Flowchart

Use for processes, decisions and pipelines. `LR` sets the direction (left to right); `TD` is top-down. The bracket style picks the node shape.

````markdown
```mermaid
flowchart LR
    A[Write .md] --> B{Lint passes?}
    B -- Yes --> C[Open PR]
    B -- No --> A
    C --> D([Published])
```
````

```mermaid
flowchart LR
    A[Write .md] --> B{Lint passes?}
    B -- Yes --> C[Open PR]
    B -- No --> A
    C --> D([Published])
```

| Source | Shape |
| --- | --- |
| `A[text]` | Rectangle |
| `A(text)` | Rounded rectangle |
| `A([text])` | Stadium (pill) |
| `A{text}` | Diamond, for decisions |
| `A((text))` | Circle |
| `A[(text)]` | Cylinder, for a database |

| Source | Arrow |
| --- | --- |
| `A --> B` | Solid arrow |
| `A --- B` | Line, no arrowhead |
| `A -.-> B` | Dotted arrow |
| `A ==> B` | Thick arrow |
| `A -- label --> B` or `A -->\|label\| B` | Arrow with a label |

Group related nodes with a **subgraph**:

````markdown
```mermaid
flowchart TD
    subgraph Client
        UI[Browser]
    end
    subgraph Server
        API[API] --> DB[(Database)]
    end
    UI --> API
```
````

```mermaid
flowchart TD
    subgraph Client
        UI[Browser]
    end
    subgraph Server
        API[API] --> DB[(Database)]
    end
    UI --> API
```

### Sequence diagram

Use to show messages passing between parts of a system over time. Time runs downward. `->>` is a request (solid line) and `-->>` a reply (dashed line).

````markdown
```mermaid
sequenceDiagram
    participant U as User
    participant A as API
    participant D as Database
    U->>A: GET /orders/42
    A->>D: SELECT * FROM orders WHERE id = 42
    D-->>A: row
    A-->>U: 200 OK (JSON)
```
````

```mermaid
sequenceDiagram
    participant U as User
    participant A as API
    participant D as Database
    U->>A: GET /orders/42
    A->>D: SELECT * FROM orders WHERE id = 42
    D-->>A: row
    A-->>U: 200 OK (JSON)
```

### Class diagram

Use for types and their relationships. `<|--` is inheritance; `+` marks a public member and `-` a private one.

````markdown
```mermaid
classDiagram
    class Shape {
        +double Area()
    }
    class Circle {
        -double radius
        +double Area()
    }
    class Square {
        -double side
        +double Area()
    }
    Shape <|-- Circle
    Shape <|-- Square
```
````

```mermaid
classDiagram
    class Shape {
        +double Area()
    }
    class Circle {
        -double radius
        +double Area()
    }
    class Square {
        -double side
        +double Area()
    }
    Shape <|-- Circle
    Shape <|-- Square
```

### State diagram

Use for something that moves between a fixed set of states. `[*]` is the start or end point.

````markdown
```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> InReview : open PR
    InReview --> Draft : changes requested
    InReview --> Merged : approved
    Merged --> [*]
```
````

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> InReview : open PR
    InReview --> Draft : changes requested
    InReview --> Merged : approved
    Merged --> [*]
```

### Entity relationship diagram

Use for database tables and how they relate. The symbols at each end of a line give the **cardinality** (how many rows on each side): `||` means exactly one, `o{` means zero or more.

````markdown
```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_LINE : contains
    CUSTOMER {
        int id PK
        string name
    }
    ORDER {
        int id PK
        int customer_id FK
        date placed_on
    }
```
````

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_LINE : contains
    CUSTOMER {
        int id PK
        string name
    }
    ORDER {
        int id PK
        int customer_id FK
        date placed_on
    }
```

### Gantt chart and pie chart

Use a Gantt chart for a simple schedule and a pie chart for proportions.

````markdown
```mermaid
gantt
    title Docs refresh
    dateFormat YYYY-MM-DD
    section Writing
        Draft pages   :a1, 2026-01-05, 5d
        Review        :after a1, 3d
    section Release
        Publish       :2026-01-15, 1d
```
````

```mermaid
gantt
    title Docs refresh
    dateFormat YYYY-MM-DD
    section Writing
        Draft pages   :a1, 2026-01-05, 5d
        Review        :after a1, 3d
    section Release
        Publish       :2026-01-15, 1d
```

````markdown
```mermaid
pie title Time spent on a docs page
    "Writing" : 50
    "Reviewing" : 30
    "Formatting" : 20
```
````

```mermaid
pie title Time spent on a docs page
    "Writing" : 50
    "Reviewing" : 30
    "Formatting" : 20
```

Mermaid has more types (`gitGraph`, `mindmap`, `timeline`, `journey`, `quadrantChart` and others). See the [Mermaid documentation](https://mermaid.js.org/intro/) for the full syntax.

## Mermaid tips and pitfalls

- **Quote labels that contain punctuation.** Brackets, parentheses and some symbols end a label early: write `A["Call Save()"]`, not `A[Call Save()]`.
- **Don't name a node `end`** in a flowchart. It closes a subgraph. Use `End` or `done`.
- **Comments** start with `%%` on their own line.
- **Add an accessible description.** Screen readers can't read the drawn shapes. Add `accTitle:` and `accDescr:` lines after the diagram type:

  ```text
  flowchart LR
      accTitle: Publishing flow
      accDescr: A page is written, linted, then opened as a pull request.
      A[Write] --> B[Lint] --> C[PR]
  ```

- **Let the host choose colors.** GitHub switches Mermaid to a dark theme in dark mode on its own. Hard-coded colors (`style A fill:#fff`) can become unreadable on the other theme.
- **Keep diagrams small.** Past 15–20 nodes, the layout gets crowded and hard to read. Split it into two diagrams.
- **Test in the target renderer.** Hosts pin different Mermaid versions, so a newer diagram type may not render everywhere. The [Mermaid Live Editor](https://mermaid.live) previews source as you type.
- **Need it somewhere without Mermaid?** Export an SVG with the Mermaid CLI (`npx -p @mermaid-js/mermaid-cli mmdc -i diagram.mmd -o diagram.svg`), commit the `.mmd` source next to it, and embed the SVG as an image.

## Animated images: GIF, APNG, WebP and SVG

Any animated image format works with the normal image syntax from [Syntax basics](02-syntax-basics.md). The renderer just displays the file; the browser plays the animation.

```markdown
![Typing a command in the terminal and seeing the output](../images/cli-demo.gif)
```

| Format | Best for | Notes |
| --- | --- | --- |
| GIF | Short screen recordings | Supported everywhere, but limited to 256 colors and files get large fast |
| APNG / animated WebP | Screen recordings with smoother color | Smaller than GIF; supported in all current browsers |
| Animated SVG | Simple vector motion: loaders, highlighted steps, diagrams that build up | Tiny file, sharp at any size; see below |

None of these can be paused by the reader on most hosts, so keep loops short and subtle.

## Animated SVG

**SVG** (Scalable Vector Graphics) is an image format written as XML text: shapes, paths and text instead of pixels. An SVG file can also contain **animation**, either CSS `@keyframes` in a `<style>` element or SVG's own `<animate>` elements (called **SMIL** animation). When you embed the SVG file as an image, the browser runs that animation.

This file is in the repository at [`images/loading-dots.svg`](../images/loading-dots.svg):

![Three dots that fade in and out one after another](../images/loading-dots.svg)

Its source, with CSS animation:

```xml
<svg xmlns="http://www.w3.org/2000/svg" width="120" height="30" viewBox="0 0 120 30" role="img" aria-labelledby="title">
  <title id="title">Three dots that fade in and out one after another</title>
  <style>
    .dot { fill: #0969da; animation: pulse 1.2s ease-in-out infinite; }
    .d2 { animation-delay: -1.0s; }
    .d3 { animation-delay: -0.8s; }
    @keyframes pulse {
      0%, 100% { opacity: 0.2; }
      50% { opacity: 1; }
    }
    @media (prefers-reduced-motion: reduce) {
      .dot { animation: none; opacity: 1; }
    }
  </style>
  <circle class="dot" cx="30" cy="15" r="8"/>
  <circle class="dot d2" cx="60" cy="15" r="8"/>
  <circle class="dot d3" cx="90" cy="15" r="8"/>
</svg>
```

The same pulse with SMIL instead of CSS, on one circle:

```xml
<circle cx="30" cy="15" r="8" fill="#0969da">
  <animate attributeName="opacity" values="0.2;1;0.2" dur="1.2s" repeatCount="indefinite"/>
</circle>
```

### What works and what doesn't

Embedding an SVG as an image (`![]()` or `<img>`) loads it in a locked-down **image mode**: it is drawn like a picture, not run like a web page. That is why it is allowed on GitHub at all.

| Inside the SVG file | Works when embedded as an image? |
| --- | --- |
| CSS `@keyframes` and `transition` in an internal `<style>` | Yes |
| SMIL `<animate>`, `<animateTransform>`, `<animateMotion>` | Yes |
| `@media (prefers-reduced-motion)` and `(prefers-color-scheme)` | Yes |
| JavaScript (`<script>`, `onclick`) | No, never runs |
| Hover, click or any interaction | No, the image doesn't receive events |
| External fonts, images or stylesheets | No, not loaded. Convert text to paths or use system fonts |
| A video inside the SVG (`<foreignObject>` with `<video>`) | No |

Two things to be clear about:

- **SVG animates vector shapes; it can't hold a video.** A recording of your screen is pixels, so use GIF, WebP or real video for that (next section).
- **Inline `<svg>` written directly in the `.md` file doesn't work on GitHub.** The sanitizer strips it. Save the SVG as a file and link to it. Static site generators like MkDocs and Docusaurus do allow inline SVG.

## Video

Markdown has no video syntax, and support depends heavily on the host.

### On GitHub: upload the file

On github.com, drag an `.mp4`, `.mov` or `.webm` file into the editor of an issue, pull request, discussion, or a Markdown file edited in the browser. GitHub uploads it and inserts a URL like this:

```markdown
https://github.com/user-attachments/assets/1a2b3c4d-0000-0000-0000-000000000000
```

When that URL is **alone in its own paragraph** (a blank line above and below), GitHub shows a video player. Inside a sentence, it is just a link.

- Use H.264 `.mp4` for the best browser compatibility.
- GitHub's [Attaching files](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/attaching-files) page lists the size limits (10 MB for free-plan repositories and 100 MB for paid plans at the time of writing).
- Don't rely on `<video src="demo.mp4">` pointing at a file committed to the repository. GitHub doesn't reliably play it; use the upload flow.

### On other renderers: the `<video>` tag

Renderers that allow raw HTML (VS Code preview, MkDocs, Docusaurus, Hugo, Jekyll) accept the standard HTML element:

```html
<video src="../images/setup-walkthrough.mp4" controls muted width="640">
  Your viewer can't play this video. <a href="../images/setup-walkthrough.mp4">Download it</a>.
</video>
```

`controls` shows play and pause buttons; the text inside shows only where video isn't supported. Commit large video files with **Git LFS**, or host them elsewhere, so they don't bloat the repository history.

### YouTube and other hosted video

GitHub strips `<iframe>`, so a YouTube embed won't render. Use a clickable thumbnail instead: an image wrapped in a link.

```markdown
[![Watch the five-minute setup walkthrough](https://img.youtube.com/vi/VIDEO_ID/hqdefault.jpg)](https://www.youtube.com/watch?v=VIDEO_ID)
```

Replace `VIDEO_ID` with the ID from the video's URL (the part after `v=`).

## Maps and 3D models

GitHub renders a few more fenced block types besides Mermaid. They are GitHub-specific: other renderers show the raw text.

| Fence tag | Renders as |
| --- | --- |
| `geojson` | Interactive map of the GeoJSON features |
| `topojson` | Interactive map of the TopoJSON data |
| `stl` | Interactive 3D model from ASCII STL |

````markdown
```geojson
{
  "type": "Point",
  "coordinates": [-0.1276, 51.5072]
}
```
````

See GitHub's [Creating diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams) page for full examples.

## Choosing a format

| You want to show | Use |
| --- | --- |
| A process, architecture or data model that will change | Mermaid |
| A polished diagram with exact layout | A static SVG exported from a drawing tool |
| A short UI interaction (under ~10 seconds) | GIF or animated WebP |
| Simple vector motion: a loader, a step being highlighted | Animated SVG |
| A walkthrough with sound, or anything over ~15 seconds | Video (upload on GitHub, `<video>` elsewhere, or a YouTube thumbnail link) |

## Accessibility

- Give every image and animation **alt text** that says what it shows. For Mermaid, use `accTitle` and `accDescr`.
- Never put information **only** in an animation or video. State the key point in the text as well.
- Avoid flashing (more than three flashes per second) and keep looping animations subtle.
- In animated SVGs, add a `prefers-reduced-motion` rule so readers who turned off animation in their system settings see a still image.
- Prefer video with `controls` over long autoplaying GIFs: video can be paused, GIFs usually can't.

---

[← Markdown wiki](../README.md) | [Previous: Extended syntax](03-extended-syntax.md) | [Next: Best practices →](05-best-practices.md)
