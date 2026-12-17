# GPAC Wiki Theme Customizations

## Overview

The wiki customizes the mkdocs-material theme through `overrides/` (`custom_dir` in `mkdocs.yml`),
and through the CSS and JS files of `docs/stylesheets` and `docs/javascripts` (`extra_css` and
`extra_javascript` in `mkdocs.yml`).

## Overrides

| File | Changes |
|---|---|
| `main.html` | `content`: Edit button (hidden on the home page, `Filters/` and `MP4Box/`), then the page content. `site_nav`: left sidebar (navigation), right sidebar (keyword cloud, table of contents, desktop feedback). `footer`: mobile feedback, then material's footer. `scripts`: material's scripts, then `main.js` as a module. |
| `partials/header.html` | Header title, GitHub link, Settings menu (levels, collapse all, dark mode). |
| `partials/keywords-cloud.html` | Glossary keyword cloud and its modal. |
| `404.html` | 404 page adapted to the glossary. |

## JavaScript

The files of `docs/javascripts` are plain scripts loaded in the order of `extra_javascript` in
`mkdocs.yml`. They share global functions: a function defined in one file is called from another.
Each feature starts on `DOMContentLoaded`. Preferences are kept in `localStorage`.

### Page layout: `domManipulation.js`

- `initializeCollapseSections`: wraps the page content in `.article-content`, and each `h2` with
  the content that follows it in a `.collapse-section`. A click on the `h2` opens or closes it
  (`toggleSection`).
- `handleTOCLinks`, `handleInitialHash`, `openCollapsedSection`: a TOC link or a URL `#anchor`
  opens the section that contains its target.
- `initializeHeaderTitle`: after 100 px of scrolling, the header shows the page title instead of
  the site name (`show-page-title`).
- `initializeGlossaryPage`: adds the `glossary-page` class to the body of `/glossary/` pages.

### Settings and levels: `levels.js`

- `initializeSettings`: Settings menu of the header, and the "collapse all" switch
  (`toggleAllSections`, saved as `collapseAll`).
- `initializeLevelManagement`, `handleLevelChange`: Beginner/Expert switch (`#level-switch`),
  saved as `userLevel` (default `expert`). A change re-applies the three filters below and reloads
  the keyword cloud.
- `filterContent`: only in `Howtos/` pages, hides the sections whose `h2` has no
  `data-level="beginner"` (or `all`) in beginner mode.
- `updateTOCVisibility`: in beginner mode, keeps only the TOC entries of beginner sections.
- `updateOptionsVisibility`: in beginner mode, keeps only the `.option` blocks whose anchor has
  `data-level="basic"` (filter options).
- `setTemporaryExpertMode`, `revertFromTemporaryExpertMode`: a search result page (`?h=` in the
  URL) switches to expert mode until the next page, so the searched text is not hidden.

Tagging the content with levels is described in `content-tagging-system.md`.

### Keyword cloud: `fetchFunctions.js`, `keywordsFinder.js`, `keywordsDisplay.js`, `cache.js`

- `fetchKeywords` loads `/data/keywords.json`: an object `definitions`, keyed by uppercase keyword,
  with `description`, `level`, `category`, and optionally `aliases`, `glossaryPage`, `url`.
- `findKeywordsInContent` fetches the current page, reads its text and keeps the keywords found at
  least twice.
- `displayKeywords` fills `#dynamic-words-cloud` with the keywords of the selected level (or
  `all`), and hides the cloud when there is none.
- `getCache`, `setCache`: JSON in `localStorage` (`keywordsCache`, `definitionsCache`).

### Keyword modal: `modalFunctions.js`

- `openModal`, `setModalContent`: hovering a keyword of the cloud opens `#modal` next to the cloud,
  with the description and the aliases. The title links to the tags page (`/tags/#<keyword>`);
  "Read More" links to `/glossary/<keyword>` (or `url`) when `glossaryPage` is set.
- `startCloseModalTimer`, `keepModalOpen`, `closeModal`: the modal closes after leaving it, or with
  its close button.

### Entry point: `main.js`

- `initializeApp`: calls the initializations of the other files, then `fetchKeywords`.
- `initializeFeedback`: desktop and mobile feedback blocks; a click disables the buttons, shows a
  thank-you note and fades the block out.
- `handleNavigation`, `handlePopState`: leaving a page in temporary expert mode restores beginner
  mode first.
- `handleSearchPageCollapse`: on a search result page, opens all sections when "collapse all" is
  on, and closes them again on the next page.

## Customizing

- Override material's blocks in `main.html`, and call `{{ super() }}` to keep material's content.
  Do not copy a whole material template such as `base.html`: it contains the hashed asset names
  (`main.<hash>.min.css`, `bundle.<hash>.min.js`) that each material release renames, so a copy
  breaks the site after an upgrade.
- The CSS and JS of `docs/` target material's `md-*` classes and the ids of the overrides: keep them
  when changing a template.

## Upgrade

The theme version is pinned in `README.md` and `.github/workflows/.mkdocs-deploy.yml`. To upgrade,
change it in both files, then build and check the site.

> **Warning:** mkdocs-material 9.8.0 and later require Python 3.11 or newer. The deploy workflow
> uses Python 3.10, where the latest installable version is 9.7.7. To go beyond 9.7.7, also raise
> `python-version` in `.github/workflows/.mkdocs-deploy.yml`.

Tested: mkdocs-material 9.8.2 with Python 3.11 and mkdocs 1.6.1. The site builds and the overrides
work as before. Visible change: a breadcrumb above the content (`navigation.path`). New build
warnings: `tags_file` of the `tags` plugin and `files._files` in `scripts/mkdocs_hooks.py` are
deprecated.

To check a build locally, serve the built folder as the server root: the keyword cloud loads
`/data/keywords.json` from the root.
