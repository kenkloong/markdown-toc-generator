# Markdown TOC Generator

A tiny single-file web tool that turns Markdown headings into a clickable table of contents. No build step, no dependencies, no server — everything runs in your browser.

## Features

- Parses `#`–`######` headings from pasted Markdown
- GitHub-style anchor slugs (with `-1`, `-2` suffixes for duplicate headings)
- Bullet or numbered list output
- Adjustable min/max heading level
- One-click copy, live preview as you type

## Usage

Open `index.html` in any browser, paste your Markdown, and copy the generated TOC into the top of your document.

## Example

Input:

```markdown
# My Project
## Installation
## Usage
### Basic usage
```

Output:

```markdown
- [Installation](#installation)
- [Usage](#usage)
  - [Basic usage](#basic-usage)
```

## License

MIT
