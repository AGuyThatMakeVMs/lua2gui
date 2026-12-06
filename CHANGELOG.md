# Changelog

All notable Lua2Gui updates are documented here, newest first.

## [Unreleased]

- Future updates will be recorded here before or alongside implementation.

## [2026-12-06] RBXMX export reliability and source preservation

### Fixed
- Added the standard UTF-8 XML declaration to generated Roblox model files.
- Added pre-download validation for XML well-formedness, Roblox model header, object classes, unique referents, and Properties sections.
- Changed automatic preservation of source code to use a ModuleScript rather than a runnable LocalScript.
- Changed the no-static-UI fallback to preserve source in a non-running ModuleScript instead of creating a LocalScript that could execute unexpectedly.

### Improved
- Enabled safe original-source preservation by default, while retaining a user-controlled option to omit it.
- Clarified in the export interface that RBXMX is Roblox's XML-based model format and that the downloaded file uses the .rbxmx extension.
- Updated export labels and copy confirmation to distinguish the Roblox model file from its readable XML representation.

### Files changed
- Updated `assets/js/app.js`, `index.html`, `README.md`, and `CHANGELOG.md`.

### Test results
- JavaScript syntax and end-to-end Roblox Studio import have not yet been verified in Roblox Studio.
- Browser-side structural validation now blocks malformed or incomplete model XML before download.

### Known issues
- The static converter only reconstructs supported Instance creation and property expressions. Dynamic layouts, conditional creation, service-driven behavior, and unsupported Luau expressions still require manual review in Studio.
- A successful XML structure check does not guarantee every Roblox class/property combination is accepted by Studio.


## [2026-12-05] Crawlability and SEO validation improvements

### Added
- Added a clear primary H1 to the homepage so its main topic is explicit in the document structure.
- Added a crawlable homepage section linking directly to the converter guide, RBXMX export guide, quick-start guide, component library, and educational article.
- Added explicit XML content-type, cache, and nosniff headers for every published sitemap file.
- Expanded GitHub Actions to parse every XML sitemap, validate sitemap-index membership and canonical URL hosts, verify robots.txt, and check essential metadata on all indexable landing pages.

### Improved
- Made sitemap delivery headers consistent across the sitemap index and all child sitemaps.
- Added automated checks for page titles, descriptions, canonical URLs, a single H1, and accidental noindex directives.

### Files changed
- Updated `index.html`, `_headers`, `.github/workflows/validate.yml`, `README.md`, and `CHANGELOG.md`.

### Test results
- Automated validation is configured to run in GitHub Actions; results are pending after push.
- Public Googlebot fetch and Search Console processing cannot be confirmed from repository checks alone.

### Known issues
- Search Console may continue to show a pending or generic fetch status until Google processes the sitemap.
- Sitemap submission does not guarantee crawling or indexing.

## [2026-12-05] SEO pages and sitemap index

### Added
- Added unique, crawlable landing pages for the Roblox Lua-to-GUI converter, RBXMX export, UI component library, quick-start guide, and an educational blog article.
- Added a human-readable HTML sitemap at `/sitemap.html`.
- Split XML discovery into pages, tools, libraries, and blog sitemaps, coordinated by a root `sitemap.xml` sitemap index.
- Kept `robots.txt` pointing at the root sitemap index.

### Improved
- Added unique page titles, meta descriptions, canonical URLs, and internal links to the new SEO pages.
- Documented the sitemap structure and Search Console submission path in README.

### Files changed
- Added `tools/lua-to-roblox-gui/index.html`, `tools/rbxmx-export/index.html`, `library/index.html`, `guide/index.html`, `blog/roblox-lua-to-gui-converter/index.html`, `sitemap.html`, `sitemap-pages.xml`, `sitemap-tools.xml`, `sitemap-libraries.xml`, `sitemap-blog.xml`.
- Updated `sitemap.xml`, `README.md`, and `CHANGELOG.md`.

### Test results
- Pending GitHub Actions validation and Cloudflare Pages deployment.

### Known issues
- Search Console must fetch the deployed sitemap index after deployment; submission does not guarantee indexing.
- New pages may take time to be crawled and indexed.

## [2026-11-15] Brand icon

### Added
- Replaced the generic browser favicon with a bold neon-green code mark matching the supplied Lua 2 Gui logo artwork on a black rounded-square background.
- Added an Apple touch icon reference and refreshed the favicon cache version.

### Files changed
- `favicon.svg`, `index.html`, `README.md`, `CHANGELOG.md`.

### Test results
- Pending GitHub Actions validation and Cloudflare Pages deployment.

### Known issues
- Some browsers may cache the previous favicon until the page is refreshed or the browser cache updates.

## [2026-11-15]

### Added
- Added a ChatGPT-style desktop sidebar with direct access to Converter, UI Library Hub, Export Center, Quick Guide, Preview Settings, and Community.
- Added a mobile hamburger menu with a slide-in drawer, scrim, Escape handling, and automatic close after navigation.
- Added Flaticon Uicons Bold Rounded and Solid Rounded icon fonts for consistent navigation icons, with visible Flaticon attribution.
- Added an automatic "Made with Lua 2 Gui" watermark TextLabel to every generated ScreenGui in RBXMX output and the visual preview.

### Improved
- Reorganized the page into a responsive app shell while preserving the converter, parser, component library, SEO sections, and existing export controls.
- Added anchor targets for the main tools so sidebar navigation works on desktop and mobile.

### Fixed
- Kept the watermark out of the original .lua / .luau source download; only generated model exports are branded.

### Files changed
- index.html, assets/css/app.css, assets/js/app.js, README.md, CHANGELOG.md, docs/ARCHITECTURE.md, .github/workflows/validate.yml.

### Test results
- Passed: GitHub Actions validation run #9 succeeded, including JavaScript syntax checks and required asset/navigation/watermark checks.

### Known issues
- Flaticon icon fonts require an internet connection.
- The watermark is a small visible Roblox TextLabel at the bottom-right of each generated ScreenGui and can be moved or removed in Roblox Studio.
- Cloudflare Pages deployment is not confirmed until the Pages build finishes.

## [2026-11-13]

### Added
- Added the UI Library Hub with six original Roblox Luau starter components.
- Added live search and category filters for panels, controls, and feedback patterns.
- Added one-click insertion of component source into the main editor.
- Expanded GitHub Actions validation to syntax-check the new library module and verify its page wiring.

### Improved
- Added a responsive component-card layout with empty-search feedback and accessible labels.
- Kept the component catalog in its own `assets/js/library.js` module instead of expanding the converter core.
- Updated project documentation to describe the new library module and workflow.

### Preserved
- Kept the existing parser, static preview, object inspector, RBXMX/ZIP export, and Discord community link.
- Kept the site account-free. No login or signup flow was added.

### Notes
- The new entries are starter templates, not complete third-party UI frameworks such as Rayfield or Fluent.
- The preview remains static and does not execute Luau or Roblox runtime behavior.
- Gemini integration is not enabled yet because no API key or protected Cloudflare backend has been configured.

## [2026-11-11]

### Added
- Added a Discord Community section with a direct invite for support and feature suggestions.
- Added project documentation in `README.md` and `docs/ARCHITECTURE.md`.
- Added a GitHub Actions workflow to validate JavaScript syntax and required static assets.

### Improved
- Refreshed the interface into a more organized Studio-style workspace.
- Split the app's styles and browser logic into `assets/css/app.css` and `assets/js/app.js`.
- Improved responsive layout for phones and desktops, preview workspace spacing, and inspector panels.
- Added Ctrl/Cmd + Enter as a shortcut to refresh the preview.
- Improved preview resizing behavior when the browser layout changes.

### Preserved
- Kept the existing Lua/Luau conversion flow and RBXMX/ZIP export.
- Kept the object hierarchy, properties inspector, SEO content, and Discord invite.
- Kept pasted Luau as text. The preview does not execute scripts or Roblox runtime behavior.

### Notes
- The preview remains a static rendering of supported GUI declarations. Dynamic callbacks, services, and runtime behavior are not simulated.
- Cloudflare Pages deployment must complete before the live site reflects the latest GitHub changes.
