# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev       # Start Vite dev server
npm run build     # Build to docs/ (used for GitHub Pages deployment)
npm run preview   # Preview the production build locally
npm run lint      # Run ESLint
```

There is no test suite configured in this project.

## Architecture

This is a React 19 single-page app built with Vite 6. Entry point is `src/main.jsx`, which mounts into `<div id="root">` in `index.html`.

**Key config details:**
- Build output goes to `docs/` (not the default `dist/`), which serves as the GitHub Pages source.
- `base: './'` in `vite.config.js` ensures assets use relative paths for GitHub Pages compatibility.
- The React Compiler (`babel-plugin-react-compiler`) is enabled via the Vite plugin — avoid manual `useMemo`/`useCallback` optimization as the compiler handles this automatically.
- Styling uses [Pico CSS](https://picocss.com/) (`@picocss/pico`), a classless CSS framework — style by using semantic HTML elements rather than utility classes.

## GitHub Actions / Claude Integration

Two Claude Code workflows are configured:

- **`claude.yml`** — triggers Claude on `@claude` mentions in issues, PRs, and comments using `anthropics/claude-code-action@beta`. Requires `ANTHROPIC_API_KEY` secret.
- **`claude-code-review.yml`** — automatically runs Claude code review on every opened or updated PR.

To invoke Claude on a GitHub issue or PR comment, mention `@claude` in the body.
