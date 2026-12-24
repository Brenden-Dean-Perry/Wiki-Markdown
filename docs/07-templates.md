# Templates

[← Markdown wiki](../README.md) | [Previous: Styling and rendering](06-styling-and-rendering.md) | [Next: Troubleshooting →](08-troubleshooting.md)

Copy one of these to start a new file, then replace every `<placeholder>`. Each follows the rules in [Best practices](05-best-practices.md).

## README

The landing page for a project or folder. Answer “what is this and how do I use it” in the first screen.

````markdown
# <Project name>

<One or two sentences: what it does and who it is for.>

## Requirements

- <Runtime and version, e.g. Node.js 20+>
- <Other dependency>

## Installation

```bash
<install command>
```

## Usage

```bash
<most common command>
```

<Short explanation of the output or next step.>

## Configuration

| Option | Description | Default |
| --- | --- | --- |
| `<name>` | <what it controls> | `<value>` |

## License

<License name>. See [LICENSE](LICENSE).
````

## How-to guide

One task, start to finish. The title starts with a verb.

````markdown
# <Verb> <thing>

<One sentence: what the reader will have done by the end.>

## Before you start

- <Prerequisite>
- <Access or permission needed>

## Steps

1. <First action.>

   ```bash
   <command>
   ```

2. <Second action.>
3. <Third action.>

## Check it worked

<What the reader should see.>

## Next steps

- [<Related guide>](<relative-path>.md)
````

## Reference page

For looking things up: options, commands, fields. Mostly tables.

````markdown
# <Thing> reference

<One sentence on what this page lists.>

## <Group name>

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `<name>` | <type> | <description> | `<value>` |

## Examples

```<language>
<example>
```
````

## Changelog

Newest version first, in the [Keep a Changelog](https://keepachangelog.com) format.

```markdown
# Changelog

## [Unreleased]

## [1.2.0] - 2026-12-20

### Added

- <New feature.>

### Changed

- <Change in existing behaviour.>

### Fixed

- <Bug fix.>

### Removed

- <Removed feature.>
```

## Note or meeting page

```markdown
# <Topic> — <YYYY-MM-DD>

## Summary

<Two or three sentences: what was decided or learned.>

## Details

- <Point>
- <Point>

## Actions

- [ ] <Action> — <owner>, due <date>
```

---

[← Markdown wiki](../README.md) | [Previous: Styling and rendering](06-styling-and-rendering.md) | [Next: Troubleshooting →](08-troubleshooting.md)
