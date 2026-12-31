# StackPilot

A static directory of AI, design, development, productivity and marketing tools. "StackPilot" is a working name.

## Tech stack

- Plain HTML, CSS and vanilla JavaScript. No framework, bundler, TypeScript or CSS preprocessor.
- No `package.json` and no npm dependencies. Node scripts are ES modules (`.mjs`) that use only `node:` built-ins. Keep it that way unless asked.
- `scripts/build.mjs` generates the static pages.
- Netlify hosts the repo root and runs the build on every deploy (`netlify.toml`).
- Inter comes from Google Fonts, with a system font fallback.

## Commands

```bash
node scripts/build.mjs          # regenerate all generated pages and js/pages.js
node tests/validate-data.mjs    # check js/data.js (exit code 1 on problems)
python3 -m http.server 8000     # serve at http://localhost:8000
```

There is no linter or formatter. The render check runs in a browser: serve the site, then open
`http://localhost:8000/tests/render-check.html`. It opens every card and popup and fails on raw or empty values.

Before finishing a change, run the validator and the build. After UI or data changes, also do the render check.
View generated pages through the server, because their links are root-relative.

## Generated files: never edit by hand

`tools/`, `comparisons/`, `categories/` and `js/pages.js` are written by the build, which overwrites or deletes
what is there. They are committed, so rebuild and commit them together with their source.

| To change | Edit |
| --- | --- |
| Tool basics, comparison popups, guides, categories, logo list | `js/data.js` |
| Long-form tool page content, including pricing tables | `content/tools/<slug>.json` |
| Full comparison page content | `content/comparisons/<slug>.json` |
| Category intros and SEO text | `content/categories.json` |
| Header, mobile menu, footer, icons, favicon, popup `<dialog>` | `index.html` |
| Generated page templates and `<head>` | `scripts/build.mjs` |
| Styles, for every page | `css/styles.css` |

## How it fits together

- `index.html` is both the homepage and the source of the shared layout. The build finds the shared parts by matching
  strings such as `<header class="site-header"` and `<dialog class="panel"`. If you change those opening tags, update
  `between(...)` in the build script.
- Scripts are classic deferred scripts, and order matters: `data.js`, `pages.js`, `panel.js`, then `app.js`
  (homepage) or `page.js` (generated pages). They share data through `window.StackPilot` and `window.StackPilotUI`.
- `js/panel.js` holds the DOM helpers and popups used on every page. Put shared browser behaviour there.
- Some markup exists twice: cards, tags and marks are DOM code in `js/app.js` and `js/panel.js`, and template strings in
  `scripts/build.mjs`. Change both.

## Common changes

- **Tool:** add it to `TOOLS` in `js/data.js`, then add `content/tools/<slug>.json` (copy an existing file's shape).
  Set `subcategory`: category pages group by it and leave out tools without one.
- **Comparison:** add it to `COMPARISONS` in `js/data.js`, then add `content/comparisons/<slug>.json`.
- **Category:** add it to `CATEGORIES` in `js/data.js` and to `content/categories.json`, then link it in both the
  header dropdown and the mobile menu in `index.html`. The build fails if any of these is missing.
- **Logo:** save `logos/<slug>.svg` from the vendor's official brand page and add the slug to `TOOLS_WITH_LOGO`.

A content file's name must match its slug in `js/data.js`.

## Content rules

- Slugs are lowercase with hyphens. Card descriptions are 20 words at most.
- Check prices and product facts against official sources, list those in `sources`, and set `verified` to the date
  checked (`YYYY-MM-DD`).
- Prices repeat across `startingPrice`, comparison text in `js/data.js`, and both content folders. When one changes,
  search for the old value everywhere. Only the pricing tables on comparison pages update automatically.
- Write original descriptions in British spelling ("organise", "colour").

## Code style

**All files:** 2-space indentation, no tabs. Files are named in kebab-case.

**JavaScript**
- Semicolons, single quotes, template literals for interpolation, no trailing commas.
  `TOOLS` entries in `js/data.js` mix quote styles; match the lines around you.
- `const` by default, `let` only when reassigned, never `var`.
- `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for constants and datasets.
- Arrow functions for short helpers and callbacks, `function` declarations for larger named functions.
- Browser files are wrapped in `(() => { 'use strict'; ... })();`.
- Files open with a `/* StackPilot — ... */` comment saying what they do. Other comments explain why, not what.

**Rendering safely**
- In the browser, build DOM with `h()`, `setChildren()` and `when()` from `js/panel.js`. Do not put data into `innerHTML`.
- In the build script, pass every data value through `esc()` and skip missing values with `present()` or `list()`.
- Missing data must never show as `null` or `undefined`; leave the element out.

**CSS**
- One stylesheet, in numbered sections. Use the `:root` tokens (`--ink`, `--accent`, `--s-4`, `--r-md`, `--fs-sm`)
  before adding raw values.
- Kebab-case classes, `--` for modifiers (`mark--sm`), `is-`/`has-` for state. Page prefixes: `tp-` tool pages,
  `cp-` comparison pages, `lp-` listing pages.
- Short rules go on one line; longer ones group related declarations on a line.
- Desktop-first `max-width` media queries, mainly at 960, 760 and 600px. The JS menu code relies on the 760px one.

**HTML**
- Semantic elements, double-quoted attributes, `camelCase` ids, kebab-case classes and `data-*` attributes.
- Icons are `<svg class="icon" aria-hidden="true"><use href="#i-name"/></svg>`, from the sprite in `index.html`.
- Keep the accessibility patterns: labelled sections and icon buttons, `aria-expanded` on toggles, `sr-only` text,
  visible focus and reduced-motion support.
- External links use `target="_blank" rel="noopener noreferrer"`.
