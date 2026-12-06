# Lua 2 Gui

A free browser-based Roblox UI converter. Paste or open supported Lua/Luau UI code, inspect a static preview, preserve the original source safely in a ModuleScript, and export an editable `.rbxmx` model. RBXMX is Roblox's XML-based model format.

## Project structure

- `index.html` — app markup, SEO metadata, help content, and community links.
- `assets/css/app.css` — responsive Studio-inspired interface and preview styling.
- `assets/js/app.js` — parser, static preview renderer, hierarchy inspector, and RBXMX/ZIP export.
- `assets/js/library.js` — searchable component catalog with ready-to-insert Roblox Luau starter templates.
- Flaticon Uicons Bold Rounded and Solid Rounded icon fonts — navigation and tool icons, credited in the sidebar.
- `favicon.svg` — custom Lua 2 Gui neon-green code-mark favicon, based on the supplied brand artwork.
- `assets/icons/` — app icons.
- `assets/images/` — visual assets.
- `docs/ARCHITECTURE.md` — architecture and safety notes.
- `CHANGELOG.md` — history of updates and fixes.

## Update history

See [CHANGELOG.md](CHANGELOG.md) for new features, improvements, fixes, and maintenance updates.

**Project maintenance rule:** Every future site update must add a dated entry to `CHANGELOG.md` and keep this README's project structure and feature descriptions accurate. Entries should summarize what changed, not claim features that were not implemented.

## UI Library Hub

The responsive workspace includes a desktop left sidebar and a mobile hamburger drawer with shortcuts to the converter, library, export center, preview settings, guide, and community. Flaticon Uicons provide consistent interface icons, with attribution in the sidebar.

Every generated RBXMX conversion adds a small `Made with Lua 2 Gui` TextLabel watermark to each ScreenGui. The original source download remains unchanged.

The built-in component hub provides searchable, categorized starter patterns for panels, controls, and feedback UI. Selecting a template inserts its source into the editor; the existing converter then builds the supported static preview and export. Templates are original examples, not third-party runtime frameworks.

## Run locally

Open `index.html` in a modern browser or serve this folder with any static HTTP server. No build step or package installation is required.

## Important limitations

The preview is a static representation of supported Roblox GUI declarations. It does not execute Luau, Roblox services, callbacks, or game runtime behavior. Original source is preserved by default as a non-running ModuleScript. Move code into a LocalScript or Script only after reviewing it and deciding where it should run.

## Community

Suggestions and support: https://discord.gg/hVEvfsyXZ5


## SEO pages and sitemaps

- `sitemap.xml` — sitemap index for all submitted XML sitemaps.
- `sitemap-pages.xml` — homepage and HTML sitemap directory.
- `sitemap-tools.xml` — converter, RBXMX export, and quick-start pages.
- `sitemap-libraries.xml` — UI component library landing page.
- `sitemap-blog.xml` — original educational article.
- `sitemap.html` — human-readable page directory (not the XML file submitted to Search Console).
- `robots.txt` — references the sitemap index.\n- `_headers` — serves every XML sitemap with an explicit XML content type and short cache lifetime.

SEO landing pages live in `tools/`, `library/`, `guide/`, and `blog/`. Each has a unique title, description, canonical URL, and useful page content. Keep the XML sitemaps limited to real, canonical, indexable URLs; anchor fragments and duplicate category maps are intentionally excluded.

Submit `https://lua2gui.pages.dev/sitemap.xml` in Google Search Console. Sitemap submission is a discovery hint and does not guarantee indexing.\n\nThe homepage links directly to every SEO landing page so visitors and crawlers can discover them through standard HTML links. GitHub Actions validates sitemap XML, canonical URL hosts, robots.txt, and essential page metadata (title, description, canonical URL, one H1, and no `noindex` directive).
