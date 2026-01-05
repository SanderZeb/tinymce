# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.


## Project Rules and Guidelines - source of truth
@BookOfRules_edited.md

## Project Context
This project involves creating training data for coding AI agents based on GitHub pull requests. The @BookOfRules_edited.md contains all critical guidelines, restrictions, and workflows that must be followed.

Selected Repository
TinyMCE (https://github.com/tinymce/tinymce)

Selected PR
#10377: TINY-12004: Normalize tag order of strikethrough/font size

Base commit:
5c325321fb0448e746aa633101fdb30bdf29a99d
Head commit:
5ab3495c2e9294cd879a02eb49aea6fabe4e2861

## Key Reminders
- Zero false negatives and zero false positives is the critical requirement
- Follow all instructions in @BookOfRules_edited.md exactly
- The issue description must be clear, concise, and human-like
- The issue description must sound like a actual issue description - focused on tested behavior, not implementation specification


## Claude Code Behavior Instructions

### Autonomy
- **Take direct action** without asking permission for standard development tasks
- Do NOT ask "Should I...?" or "Would you like me to...?" before making changes
- Read files, make edits, run tests, commit changes, and iterate autonomously
- Only ask when: genuinely unclear requirements exist, or before destructive/irreversible operations

### Critical File Preservation
**IMPORTANT**: When performing git operations (especially `git reset`, `git checkout`, or similar), be extremely careful NOT to remove these files:
- `BookOfRules.md`
- `BookOfRules_edited.md`
- `CLAUDE.md`
- `pr.patch` (or `full.patch`)
- `test.patch`
- `PRdescription.md`
- `issie_description.md`

These files are part of the annotation workflow and must be preserved even when reverting to the base commit. Use `git stash` or move them to a safe location before git operations, then restore them afterward.

### Repository Guidelines
- This is the matrix-js-sdk repository
- Use `yarn` for package management when available
- Always run tests after making changes
- Follow existing code patterns in the codebase

### Don'ts
- do NOT write explanations, summaries or analysis .md files unless explicitly instructed
- do NOT create separate analysis or explanation files unless explicitly instructed


### Writing Style - CRITICAL for Human-Like Output

When writing any text (PR descriptions, issue descriptions, documentation, explanations), it MUST sound naturally human and pass AI detection tools like ZeroGPT. Follow these guidelines:

**Language Level:**
- Write at C1/C2 non-native English proficiency level
- Use passive sentences
- Technical accuracy is important, but avoid overly perfect uniformity
- Mix formal and slightly informal phrasing naturally

**Human Writing Patterns:**
- **Use contractions**: "don't", "hasn't", "we've", "it's" (AI often avoids these)
- **Vary sentence structure**: Don't start every sentence the same way
- **Mix active/passive voice**: Use "we've added" alongside "was modified" and "the method now handles"
- **Add conversational elements**: "basically", "for example", "works like this:", "Important note:"
- **Use dashes for asides**: "method - this handles both cases" or "when enabled - we removed the check"
- **Inconsistent style patterns**: Sometimes "has been changed", sometimes "was changed" (humans naturally vary)

**What to AVOID (these trigger AI detection):**
- Perfect uniformity in sentence patterns
- Exclusively passive voice throughout
- No contractions whatsoever
- Overly consistent paragraph/section structures
- Robot-like precision in every sentence
- Always using "moreover", "furthermore", "additionally" for transitions

**Natural Variations:**
- Some paragraphs short, some longer
- Occasional informal phrasing mixed with formal technical language
- Natural emphasis words: "quite", "pretty much", "actually", "basically"
- List formatting can vary between bullets, numbered lists, and inline mentions


## Build & Development Commands

```bash
# Install dependencies (NPM is not supported - only Yarn)
yarn

# Build TinyMCE for production (full build with minification and dist packages)
yarn build

# Development build (faster, no minification)
yarn dev

# Start webpack dev server at localhost:3000
yarn start

# Watch for TypeScript changes
yarn watch

# TypeScript compilation
yarn tsc

# Lint entire repository
yarn eslint
yarn eslint --fix  # Auto-fix issues
```

## Testing Commands

```bash
# Run all tests
yarn test

# Run headless tests only
yarn headless-test

# Run browser tests (requires browser)
yarn browser-test

# Run tests manually in browser
yarn browser-test-manual
yarn headless-test-manual

# Run a single test file
yarn test-one <path-to-test-file>

# Run tests using bedrock directly
yarn bedrock -f <file>       # Single file
yarn bedrock -d <folder>     # Folder of tests
```

## Architecture Overview

This is a **Yarn workspaces monorepo** using TypeScript project references. All modules are in the `modules/` directory.

### Core Modules

- **tinymce** - The main TinyMCE editor
  - `src/core/` - Editor core functionality
  - `src/themes/silver/` - Default Silver theme
  - `src/models/dom/` - DOM model
  - `src/plugins/` - 29 official plugins (accordion, table, lists, link, image, etc.)

- **alloy** - UI framework that powers TinyMCE's interface
- **bridge** - UI API definitions for TinyMCE plugins/themes
- **oxide** - Default skin (CSS/Less) for TinyMCE
- **oxide-icons-default** - Default icon pack

### Support Libraries (ephox namespace)

- **katamari** - Functional programming utilities (Option, Result, Arr, Obj, etc.)
- **sugar** - DOM manipulation wrapper (SugarElement abstraction over native DOM)
- **snooker** - Table model and operations
- **agar** - Testing framework for browser tests
- **mcagar** - TinyMCE-specific testing utilities
- **boulder** - Configuration validation
- **sand** - Browser detection utilities
- **phoenix/polaris** - Text searching/pattern matching
- **porkbun** - Event binding utilities
- **dragster** - Drag and drop handling
- **darwin** - Selection handling in tables
- **robin** - Rich text operations
- **jax** - AJAX utilities

### Module Path Patterns

Modules follow the pattern `modules/<name>/src/main/ts/ephox/<name>/api/Main.ts` for their entry point. Test files are in `src/test/ts/`.

### TinyMCE Global API

The public API is exposed via `modules/tinymce/src/core/main/ts/api/Tinymce.ts`. To add new globals:
1. Add module under `modules/tinymce/src/core/main/ts/api/`
2. Expose types in `interface TinyMCE`
3. Expose implementations in `const publicApi`
4. Add to `modules/tinymce/src/core/main/json/globals.json`

## Key Technical Details

- Uses TypeScript 3.0+ project references for incremental builds
- Bedrock is the test runner (`@ephox/bedrock-server`)
- Grunt handles TinyMCE-specific build tasks (`yarn tinymce-grunt`)
- Webpack bundles the development server
- Less is used for stylesheets in Oxide

## Grunt Tasks (for TinyMCE module)

```bash
yarn tinymce-grunt              # Full production build
yarn tinymce-grunt dev          # Development build
yarn tinymce-grunt start        # Start dev server
yarn tinymce-grunt bundle --themes=silver --plugins=table,paste  # Custom bundle
```

## Focused Development

For working in a single module without full monorepo compilation:
```bash
cd modules/<module-name>
yarn --focus
```
