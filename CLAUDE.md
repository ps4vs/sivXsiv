# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a personal digital garden/knowledge base built with [Quartz v4](https://quartz.jzhao.xyz), a static site generator designed to publish Obsidian-style markdown notes as a website. The repository is based on the Quartz framework with custom configuration for personal notes, summaries, and mathematics content.

## Common Commands

### Development
```bash
# Build and serve locally (watch mode)
npx quartz build --serve

# Build for production
npx quartz build

# Build and serve the docs
npm run docs
```

### Publishing
```bash
# Sync content and push to GitHub (also pulls changes)
npx quartz sync
```

### Code Quality
```bash
# Type check
npm run check

# Format code with Prettier
npm run format

# Run tests
npm test
```

### Updating Quartz
```bash
# Pull latest Quartz updates from upstream
git pull upstream v4
cd quartz
npm i
```

## Architecture

### Directory Structure

- **`content/`** - Source markdown files and assets (Obsidian vault)
  - `assets/` - Images and other media files
  - `notes/` - General notes
  - `summaries/` - Summary documents
  - `mathematics/` - Math-related content
  - `commands/` - Command references
  - `tags/` - Tag index pages
  - Loose Pasted image files at root level

- **`quartz/`** - Quartz framework core (upstream code)
  - `components/` - React/Preact UI components (ArticleTitle, Graph, Explorer, etc.)
  - `plugins/` - Content processing plugins
    - `transformers/` - Transform markdown during parsing (syntax highlighting, LaTeX, links, etc.)
    - `filters/` - Filter content before emission (drafts, explicit filters)
    - `emitters/` - Generate output files (HTML pages, assets, RSS, sitemap)
  - `processors/` - Parse, filter, and emit pipelines
  - `styles/` - SCSS stylesheets
  - `util/` - Utility functions
  - `build.ts` - Build orchestration

- **`public/`** - Static assets copied to build output
- **`docs/`** - Documentation (can be served with `npm run docs`)

### Configuration Files

- **`quartz.config.ts`** - Main Quartz configuration
  - Site metadata (title: "siv X siv")
  - Theme settings (fonts, colors, dark mode)
  - Analytics (Plausible)
  - Plugin chain configuration (transformers → filters → emitters)

- **`quartz.layout.ts`** - Page layout configuration
  - Defines component placement (left sidebar, right sidebar, beforeBody, etc.)
  - Different layouts for content pages vs list pages
  - Uses components like Explorer, Graph, TableOfContents, Backlinks

### Build Pipeline

1. **Parse** - Markdown files → AST (using remark/rehype)
2. **Transform** - Apply transformer plugins (frontmatter, syntax highlighting, LaTeX, wiki-links, etc.)
3. **Filter** - Remove drafts and apply content filters
4. **Emit** - Generate HTML, assets, search index, RSS, sitemap

The build system uses:
- TypeScript/ESM modules
- Preact for rendering (lightweight React alternative)
- esbuild for bundling
- Worker pools for parallel processing
- File watching with chokidar for development

### Plugin System

Plugins follow three categories:

1. **Transformers** - Process markdown content (run during parsing)
   - `FrontMatter()` - Parse YAML frontmatter
   - `ObsidianFlavoredMarkdown()` - Handle Obsidian wiki-links and embeds
   - `SyntaxHighlighting()` - Code syntax highlighting with Shiki
   - `Latex()` - Render math with KaTeX
   - `CrawlLinks()` - Resolve internal links

2. **Filters** - Include/exclude content (run after transformation)
   - `RemoveDrafts()` - Filter out draft posts

3. **Emitters** - Generate output files (run at the end)
   - `ContentPage()` - Individual markdown pages
   - `FolderPage()` / `TagPage()` - Index pages
   - `Assets()` / `Static()` - Copy static files
   - `ContentIndex()` - Search index, sitemap, RSS
   - `CustomOgImages()` - Generate Open Graph images (slow, can be commented out)

## Key Technical Details

- **Node version**: >=22 (specified in package.json)
- **TypeScript**: Strict mode enabled with Preact JSX
- **Package manager**: npm (>=10.9.2)
- **Main branch**: `v4` (not `main`)
- **Markdown flavor**: Supports Obsidian-style wiki-links, GitHub Flavored Markdown, LaTeX math
- **Image handling**: Pasted images often appear at content root with timestamped names

## Development Notes

- The `quartz/` directory contains upstream Quartz code - avoid modifying unless necessary
- Customizations should be in `quartz.config.ts` and `quartz.layout.ts`
- Custom components can be added to `quartz/components/`
- The build output goes to `public/` by default
- Git ignores patterns: `private`, `templates`, `.obsidian`
- The site is deployed to Vercel at `siv-x-siv.vercel.app`
