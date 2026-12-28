# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

WordPress site for Stichting Alegria (Dutch nonprofit), run locally with Docker. Only `wordpress/wp-content/` is tracked; WP core, `wp-config.php`, plugins and uploads are gitignored. All custom work lives in the classic theme at `wordpress/wp-content/themes/alegria/`. It started from the [WP Rig](https://github.com/wprig/wprig) starter, but the WP Rig framework (component classes, `wp_rig()`, its build, test and lint tooling, Composer) has been removed. Don't reintroduce it. Site content and UI copy, including the editor UI of the custom blocks, are in Dutch.

Active plugins: Contact Form 7 (the contact form block and the newsletter popup each hardcode their form's shortcode; the form and mail templates live in the database), Flamingo, Rank Math SEO (writes the `<head>` SEO tags; set meta descriptions there, not in the theme. Its breadcrumbs are switched on by the theme's `rank-math-breadcrumbs` support and printed by the `post-header` block), Noptin, Donorbox, FluentSMTP, WebP Converter for Media.

## Environment & Commands

```bash
cp env.example .env              # then fill DB_USER, DB_PASSWORD, DB_ROOT_PASSWORD
docker compose up --build -d     # WordPress :8080, phpMyAdmin :8081
docker compose exec php bash     # Node 20 and npm live in this container, not on the host
cd wp-content/themes/alegria     # theme root inside the container (/var/www/html is ./wordpress)
```

Theme commands (run from the theme root inside the `php` container):

```bash
npm run build   # production build: assets/css + assets/js -> assets/dist, each block -> assets/blocks/<slug>/build
npm run dev     # same, unminified, rebuilding on every change under assets/ (Ctrl+C to stop)
```

Everything is in `build.mjs`: esbuild for JS, Lightning CSS for CSS. There are no tests or linters.
- **After pulling or editing sources, run `npm run build`.** Build output (`assets/dist/`, `assets/blocks/*/build/`) is gitignored, so otherwise the editor and front end load stale or missing assets.
- **Build output is owned by root,** because the container builds it.
- **CSS watching polls file mtimes** in `npm run dev`, because file events don't reliably cross the Docker bind mount.

## Deployment

`.github/workflows/deploy-theme.yml` deploys on every push to `main` (or by hand via "Run workflow"). It runs `npm ci` and `npm run build`, then mirrors the theme folder to the Plesk server over SFTP with `lftp` (`mirror --reverse --delete`; the chrooted shell has no rsync), leaving out `node_modules`, `package*.json` and `build.mjs`. Only the theme is deployed; plugins, uploads and the database are managed on the server. Connection details are repository secrets (`SSH_HOST`, `SSH_USER`, `SSH_PRIVATE_KEY`, `SSH_KNOWN_HOSTS`, `THEME_PATH`); the workflow refuses a `THEME_PATH` that doesn't end in `/wp-content/themes/alegria`. The theme's `package-lock.json` is tracked so CI builds with the locked versions.

## Architecture

**PHP.** `functions.php` only requires the files in `inc/`. These are plain hooks and functions with an `alegria_` prefix: no classes, no namespaces.
- `setup.php`:
  - theme supports and the menu locations: `primary` ("Hoofdmenu") and the three footer columns `footer-info`, `footer-projects`, `footer-contact` ("Footer: over ons / projecten / contact");
  - turns off comments, the default Posts type and the site editor.
- `post-types.php`:
  - the `newsletter` (`/nieuwsbrief/`) and `event` (`/evenement/`) CPTs, with Dutch admin labels;
  - the `event_date` date meta box;
  - the block `template` both CPTs start with (`alegria_single_template()`): `post-header`, a `txt` block, `share`, `read-more`, with all but `txt` locked against moving and removal. It only applies to new posts;
  - the event archive ordered by `event_date` DESC;
  - `flush_rewrite_rules` on theme activation.
- `assets.php`:
  - enqueues `assets/dist/main.css` and the deferred `assets/dist/navigation.js`, with its localized `alegriaNav` strings;
  - the editor stylesheet `assets/dist/editor.css`;
  - registers (does not enqueue) the shared `alegria-swiper` script and style, `assets/dist/swiper.{js,css}`;
  - the font preload;
  - `should_load_separate_core_block_assets`.
- `blocks.php`: registers every block folder and limits the editor to those blocks; `share` and `read-more` are only offered on newsletters and events.
- `navigation.php`: one walker filter on the primary menu. Every parent gets a `.dropdown` icon that `navigation.js` turns into a toggle button; parents whose URL is empty or `#` become a `<button class="submenu-toggle">`.
- `customizer.php`: the Appearance → Customize sections, all defined in the `customize_register` hook and read with `alegria_setting( $id )`. Empty settings are left out of the page.
  - "Footer": intro text, Instagram/Facebook/LinkedIn URLs, CTA button and text link;
  - "Archief: nieuwsbrieven" / "Archief: evenementen": the archive header's title (falls back to the post type name), text and button;
  - "Nieuwsbrief-popup": the popup's title and text.

  Button links use the `link` type, a text field, so `#nieuwsbrief-popup` isn't flagged as an invalid URL.
- `helpers.php`:
  - `alegria_svg( $name )` returns the inline markup of `assets/svg/<name>.svg`.
  - `alegria_button( $text, $url, $class )` returns a link with the arrow icon, or nothing when the text or URL is empty.
  - `alegria_display_date( $post_id )` returns the date to show (`iso`, `text`): the event date for events, the publish date otherwise.
  - `alegria_breadcrumbs()` returns Rank Math's breadcrumbs.

**Templates.** Classic PHP templates; there is no block theme, `templates/` folder or site editor.
- **Pages and singles:** `index.php` renders both through `template-parts/content/entry.php` (there is no `page.php` or `single.php`). The title and image come from the `post-header` block.
- **Archives:** `archive-event.php` and `archive-newsletter.php` share `template-parts/archive/header.php` (title, text and button from the Customizer) and `template-parts/archive/grid.php`.
- **Errors and empty states:** `404.php` is the not-found page; `template-parts/content/none.php` covers empty results.
- **Header and footer:** the header markup is all in `header.php`, which also prints the breadcrumb bar (not on the front page or on pages with a `post-header` block). `footer.php` uses `template-parts/footer/info.php`.
- **Shared parts:** `template-parts/social-links.php` (footer and contact block) and `template-parts/post-card.php` (newsletter-overview and read-more).
- **Newsletter popup:** `footer.php` prints `template-parts/footer/newsletter-popup.php` on every page, a native `<dialog id="nieuwsbrief-popup">` with the Customizer title and text and the CF7 form "Nieuwsbrief" (shortcode hardcoded, id `fdcb489`). Any link to `#nieuwsbrief-popup` opens it (`assets/js/newsletter-popup.js`), as does a URL ending in that hash. Styles in `_newsletter-popup.css`. Its CF7 field ids are `cf7-nb-*`, so they don't clash with the contact form's on the same page.
- **Footer layout:** on the left the logo (an `<img>` of `assets/svg/logo.svg`), intro text, round social links and the actions (a `.btn-primary` and a text link); on the right the three footer menus, each headed by its menu's name and shown only when a menu is assigned; below, a bottom bar with copyright and legal links. Stacked below `--wide-query` (64em), with the menus in three columns from `--content-query`.

The logo and social icons are inline SVGs. The mobile menu button is pure CSS.

**Custom blocks** (`assets/blocks/<slug>/`): `block.json`, `index.js`, `edit.js`, `render.php` (all blocks are server-rendered), `style.css`, optionally `editor.css`, and optionally `view.js` (`upcoming-events` and `scrolllint`, both Swiper, and `share`).
- **index.js:** registers using the name from `block.json`.
- **Registration and the allowlist.** `inc/blocks.php` registers every folder that has a `block.json`. The `allowed_block_types_all` allowlist is exactly those blocks, so no core or plugin blocks can be inserted. A new block folder is picked up automatically.
- **Imports.** Write editor code with `import … from '@wordpress/…'`. The build maps those imports to `wp.*` globals and writes the real dependency list to `build/index.asset.php`.
- **Folder names** match the block name without the namespace.
- **Keep the `wp-rig/` namespace.** All blocks use it. Pages store block names in `post_content`, so renaming it would break existing content. It's also why block wrapper classes are `wp-block-wp-rig-<slug>`.
- **The blocks:**
  - `hero`, `aboutus`, `cards` and `txt-img` (text and button beside an image; renders nothing until image and button are set; formerly `feature-split`);
  - `newsletter-overview` (latest 3) and `upcoming-events` (renders nothing when no event is dated yesterday or later);
  - `scrolllint` (decorative image strip, a continuous Swiper marquee), `txt`, `txt-txt` (title above two text columns, stacked on phones), `img`;
  - `contact-form`: title, two texts and the green social links (the footer's Customizer URLs) beside the CF7 form "Contact formulier", whose shortcode is hardcoded in `render.php`;
  - `embed-shortcode`: raw iframe/HTML only for authors with `unfiltered_html`; shortcode text is sanitized before `do_shortcode`;
  - `post-header` ("Paginakop", `multiple: false`, usable everywhere): Rank Math breadcrumbs, `<h1>`, intro, 16:9 `alegria-feature` image falling back to the featured image; only newsletters and events also show their date;
  - the newsletter/event-only template blocks (`multiple: false`): `share` (Facebook/LinkedIn share URLs and a copy-link button in `view.js`; no Instagram, which has no web share URL) and `read-more` (three others of the same type; events: upcoming first, then past. Reuses the `newsletter-overview` markup and lists its style handle in block.json).

**Do not use `ServerSideRender` in the block editor.** It does not work in this setup. `render.php` is for the front end only. In the editor, each block's `edit.js` puts its fields in `InspectorControls` and renders a client-side preview from its attributes. Shared pieces live in `assets/blocks/_shared/`:
- `controls.js`:
  - `ImageControl` stores `<name>Id`/`<name>Url`/`<name>Alt`.
  - `LinkField` and `RichTextField` are the link and rich-text sidebar fields (bold, italic, link).
  - `useMediaUrl()` resolves an image URL for previews.
- `editor-preview.js`: `PreviewCard`, `PreviewField`, `PreviewThumb` and `PreviewEmptyState`. See `txt/edit.js` for a minimal example.

Editor strings use the `alegria` text domain and are written in Dutch. Don't change attribute names: existing content stores them.

In `render.php`, output images from the stored attachment ID with `wp_get_attachment_image( $id, $size, false, $attr )`, or `wp_get_attachment_image_url()` for CSS backgrounds. WordPress adds `srcset`, dimensions, alt text and lazy-loading.

**Image sizes.** Every image call uses a named size registered in `inc/setup.php` (no core `large`/`full`):
- `alegria-card` 900×600 crop: event/newsletter cards (3:2);
- `alegria-hero` 1920×1080 crop, `alegria-portrait` 600×800 crop (cards), `alegria-square` 600×600 and `alegria-wide` 1200×600 crop (about-us), `alegria-feature` 1200×675 crop (txt-img, upcoming-events slider);
- `alegria-logo` 160px tall (scrolllint), `alegria-content` 1600px wide (img block, page featured image).

After adding or changing a size, regenerate thumbnails for existing uploads; until then WordPress serves the closest existing file.

**Swiper** (npm `swiper` 11) powers `upcoming-events` and `scrolllint`. `assets/js/swiper.js` bundles it with the A11y, Autoplay, Keyboard, Navigation and Pagination modules and sets `window.Swiper`; `assets/css/swiper.css` bundles its CSS. In block scripts, `build.mjs` resolves `import Swiper from 'swiper'` to that global and adds `alegria-swiper` to `build/view.asset.php`. The blocks list `alegria-swiper` first in their block.json `style`. So Swiper loads once, only on pages with one of these blocks. Theme it through its `--swiper-*` custom properties in the block's `style.css`.

## Front end (CSS, JS, fonts)

**CSS** is plain CSS with custom properties, custom media and nesting, compiled by Lightning CSS. Browser targets are in `build.mjs`.
- **Entry points** are the files in `assets/css/` that don't start with `_`:
  - `main.css` is the front end, loaded on every page.
  - `swiper.css` is the Swiper bundle, loaded only through the `alegria-swiper` handle.
  - `editor.css` is the editor canvas.
  - Each entry must `@import "_custom-media.css"` before using custom media queries.
- **`main.css` imports, in order:** `_custom-properties`, `_custom-media`, `_reset`, `_typography`, `_elements`, `_links`, `_header` (which imports `_navigation`), `_breadcrumbs`, `_footer`, `_accessibility`, `_buttons`, `_contact-form` (CF7 forms), `_newsletter-popup`, `_media` (iframe sizing), `_forms`, `_content` (page content, archives, single pages, pagination, alignments, layout).
- **Block styles live with each block**, in its `style.css`. WordPress inlines them only on pages that contain the block. Don't put block styles in `main.css`.
- **Breakpoints** are custom media in `_custom-media.css`, in range syntax so they don't overlap. The mobile/desktop navigation switch is `--below-desktop` `(width < 87em)` / `--above-desktop` `(width >= 87em)`, and `navigation.js` uses the same value via `matchMedia`. `--content-query` is `(width >= 48em)`, `--wide-query` `(width >= 64em)`. Block stylesheets are built separately and write their media queries out (use `47.99em` / `48em` style pairs so they don't overlap).
- **Font sizes** (`--font-size-*`) are computed from `--global-font-size: 20`. The scale is uneven on purpose (it is what the design was built on): `-regular` divides by 16 (20px) while the others divide by 20, so `-small` is 12.8px, `-medium` 19.2px, `-large` 28.8px, and `-larger` and `-xl` are both 38.4px. Don't "fix" it; components are tuned to these values.
- **Widths:** `--content-width` 50rem matches theme.json's `contentSize`; the editor uses it too.
- **Buttons:** `.btn-primary` (`_buttons.css`) is the red CTA, also applied to the menu's `.donate-menu-item > a`, whose arrow is a CSS mask, (`--color-theme-red`, hover `--color-theme-dark-red`), with an optional `<span class="btn-icon">` arrow. The CF7 submit (`.cf7-submit-btn`, class set in the form templates in the database) shares it. `.btn-secondary` is the hero's white text link.
- **Two colour systems coexist:**
  - The CSS uses its own tokens from `_custom-properties.css` (`--color-theme-primary` #1D9741, `--color-theme-red` #D32F2F, `--color-theme-light-grey`, `--header-background-color`, `--footer-background-color` #11652B, `--font-size-*`, …).
  - `theme.json` defines the editor palette (`primary`, `primary-dark`, `secondary`, `light-grey`, `black`, `white` → `--wp--preset--color--*`).

  These aren't linked; keep them in sync, or make one derive from the other.
- **Navigation state classes** used by `_navigation.css` / `_header.css`:
  - `.nav--toggled-on` on the nav while the mobile menu is open;
  - `.menu-item--toggled-on` on an open parent `li`, with `.toggle-show` on its submenu;
  - `.dropdown-toggle` is the generated submenu button;
  - `.menu-item--has-toggle` is set on parents.

**JS:** the theme scripts, loaded on every page and deferred, are `assets/js/navigation.js` (mobile menu toggle, submenu toggles, keyboard focus handling, repeating a parent link in its submenu) and `assets/js/newsletter-popup.js` (opens the popup). They build to `assets/dist/`.

**Fonts:** Rubik, as a single variable Latin WOFF2 (`assets/fonts/rubik-latin-wght-normal.woff2`, weights 300–900). `theme.json` declares it (`fontFace`), WordPress prints the `@font-face` on the front end and in the editor, and `inc/assets.php` preloads it. The CSS refers to it as `"Rubik"` via `--global-font-family`. There are no Google Fonts.

**theme.json:**
- the brand palette, with custom colours, gradients and duotone off;
- no font-size presets;
- `appearanceTools` off;
- layout `contentSize` 800px and `wideSize` 1200px;
- the Rubik font.

## Known gaps (content and copy, not code)

- **Copy:**
  - The footer content (intro text, social links, CTA), the archive headers' text and buttons, and the popup text are empty until they are filled in the Customizer.
  - The privacy and cookie links go to `/privacy-policy/` and `/cookie-policy/`.
  - The skip link reads "Skip to content" (English).
- **Settings:**
  - The site language is still English (`lang="en-US"`).
  - Most block images have no alt text.
  - Pages have no meta descriptions (Rank Math).
- **Events archive:** it lists all events, newest first; keep that in mind when writing its Customizer text.
- **Stale page:** a page with the slug `nieuwsbrief` is set as the Posts page. It's shadowed by the newsletter archive and should be removed.

## Manual WordPress setup

After a fresh install, configure these in wp-admin:
- **Static front page:** Settings → Reading.
- **Permalinks:** "Post name". Save again after changing post type slugs.
- **Menus:** assign one to the "Hoofdmenu" location, and one to each of the three "Footer: …" locations. A footer column's heading is its menu's name.
- **Footer, archive headers and newsletter popup:** Appearance → Customize → Footer / Archief: nieuwsbrieven / Archief: evenementen / Nieuwsbrief-popup.
- **"Doneer nu" item:** it becomes a red button with an arrow. Give it the CSS class `donate-menu-item`, which you enable through Screen Options → CSS Classes.
- **Thumbnails:** after installing the theme, or after changing an image size, regenerate thumbnails (the Regenerate Thumbnails plugin, or `wp media regenerate --yes` where wp-cli is available).
