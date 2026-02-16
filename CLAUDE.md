# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository is a Marp (Markdown Presentation Ecosystem) demo project. Marp converts Markdown files into presentation slides (HTML, PDF, PPTX).

Repository: `zahlenhelfer/marp-gh-demo`

## Repository Structure

```
slides/
  ├── slide.md      # Marp presentation source files
  └── assets/       # Images and other presentation assets
```

## Working with Marp Slides

Marp presentations are written in Markdown with YAML frontmatter for configuration:

```markdown
---
theme: gaia
_class: lead
paginate: true
backgroundColor: #fff
backgroundImage: url('https://marp.app/assets/hero-background.svg')
---

# Slide Title

Content here

---

# Next Slide
```

Key concepts:
- **Slide separator**: Use `---` to create new slides
- **Frontmatter**: YAML block at the top configures theme, pagination, background
- **Directives**: Special comments like `<!-- _class: lead -->` control individual slides
- **Assets**: Place images and resources in `slides/assets/`

## Marp CLI Usage

To work with Marp presentations locally, use the Marp CLI:

```bash
# Install Marp CLI (if not already installed)
npm install -g @marp-team/marp-cli

# Preview slides in browser with live reload
marp -s slides/

# Export to HTML
marp slides/slide.md -o output.html

# Export to PDF
marp slides/slide.md -o output.pdf --pdf

# Export to PPTX
marp slides/slide.md -o output.pptx
```

## Common Marp Themes

- `default` - Basic theme
- `gaia` - Modern, clean theme (currently used)
- `uncover` - Minimalist theme
- Custom themes can be defined with CSS

Reference: https://marp.app/
