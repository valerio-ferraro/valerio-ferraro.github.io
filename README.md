# Valerio Ferraro — personal website

A static, English-language personal website built with semantic HTML, CSS, vanilla JavaScript and Vite. Fonts are self-hosted. No analytics, cookies, or third-party embeds.

## Preview and publication

Work continues on `design/editorial-preview`. Pushing this branch runs build checks; GitHub Pages deploys only from `main`.

The repository and this branch are public: source files and images are readable on GitHub. The running preview is bound to `127.0.0.1`, so the preview website is available only on the local computer.

The public website is at https://valerio-ferraro.github.io/. Published internal page links include the build revision to prevent old cached pages from resurfacing during navigation. Updating `main` publishes the corresponding build automatically; publish only reviewed changes. Robots directives currently request no indexing; they are not access control.

## Run

With Node.js and npm installed:

```sh
npm ci
npm run dev
```

Open http://127.0.0.1:4173/. For a production preview, stop the development server, then run:

```sh
npm run build
npm run preview
```

Both servers listen only on the local computer. If port 4173 is occupied, stop the existing preview or select another port.

## Content

- `index.html`: one unified biography beside the supplied portrait, a copyable email address, and CV/contact links.
- `research.html`: working paper and sixteen OCPI articles, with their existing authors, dates and links. Academic work is visible; non-academic articles are collapsed by default behind a keyboard-accessible disclosure with a small black triangle. Direct #policy visits reveal it; the redundant Academic/Non-academic shortcut row is absent.
- `photography.html`: a white photography environment with an intentionally blank portfolio area awaiting the approved photographic selection. Placeholder images, captions, layout controls and viewer are absent.
- `public/files/CV-FV-2026.pdf`: the supplied CV, served directly for viewing or saving from the home-page link.
- `blog.html`: an onward link to public writing, preserving the old address without fictional blog posts.
- `404.html`: recovery links for missing pages.
- `assets/css/styles.css`: responsive layout, type, colour and motion.
- `assets/css/home.css`: the home-page name font.
- `assets/css/photography.css`: the photography page's separate typography, image layout and full-screen viewer.
- `assets/css/transitions.css`: shared page and gallery transitions.
- `assets/js/main.js`: pointer-responsive portrait and gallery viewer.
- `assets/js/navigation.js`: destination preparation on navigation intent.

The biography is based on the supplied statement of purpose. It does not assert a PhD enrolment or current university appointment. The paper abstract is preserved from the prior site; verify it against the next paper version before publication.

## Design and accessibility

Home uses a near-white background, charcoal text and the supplied colour portrait. The name uses self-hosted DM Sans Medium with natural letter spacing, and the portrait environment is 10% smaller than the original layout on desktop and phone. Research retains its ordered layout and system sans-serif body text. Its main heading uses self-hosted TeX Gyre Pagella Italic, the approved free Palatino-style alternative to Palatino eText Italic; academic and policy article titles use upright Computer Modern (CMU Serif Roman), the traditional LaTeX look, at reduced sizes with fine ochre underlines that skip letter descenders. The homepage retains a selectable email address and LinkedIn link. Other pages omit email and social references, and no GitHub profile link is displayed. The fonts are self-hosted with their licenses. The exact ochre accent is RGB(255, 191, 24), `#ffbf18`. On white, dark link text with ochre underlines keeps the accent readable.

Photography uses pure white, dark text, DM Sans navigation and Libre Caslon Display for its heading. The portfolio area is intentionally empty; no placeholder imagery or gallery controls are displayed or loaded. The gallery styles and JavaScript remain available for the eventual photographic selection. All fonts are served locally with their licenses.

Page changes use native cross-document View Transitions: the wordmark, navigation labels and main heading move between their positions over 240ms while the remaining content blends in. The production build embeds each environment's WOFF2 fonts in its own blocking stylesheet, without a second font request. Before painting, the small navigation module creates loaded binary FontFaces from those sources, so the transition captures final text metrics. The CSS remains a complete font-loading fallback without JavaScript. Home loads only its name font; Research and Photography keep their fonts in separate stylesheets. Photography's fonts are compressed by about 60% compared with the previous TTF files. Where supported, the browser prerenders navigation destinations on hover or touch intent; data-saving connections opt out. Other browsers receive document prefetch hints. Gallery layout switches animate individual frames when a populated gallery is present. Reduced-motion preferences disable both kinds of animation. Navigation, browser history, anchors, and no-JavaScript links remain native. Browsers without native transition support use ordinary page navigation.

Research and section links work without JavaScript. The portrait uses an 81-pose grid (9 × 9) generated directly from the supplied original PICT_20260903_113453.JPG with LivePortrait, without creating a separately restyled master. The offline model keeps the original source appearance/expression while varying head yaw by ±12 degrees, pitch by ±8 degrees, and eye direction together. These are model-generated approximations; they are not exact untouched photographs or a reconstructed 3D head. The no-JavaScript, reduced-motion, loading and failure fallback is a direct crop of the original photo.

`public/images/portrait-live/manifest.json` defines the two WebP atlases, cell dimensions, neutral pose and eye midpoint. Desktop cells are 256 × 256; phone/coarse-pointer cells are 160 × 160. A canvas draws only the selected frame; a critically damped controller smooths pose changes without crossfading faces or adding synthetic pupil overlays. Mouse movement follows the pointer; touch interaction over the portrait preserves normal page scrolling. Movement returns to neutral when focus or visibility is lost, and animation stops once settled. Reduced-motion visitors do not download an atlas. Asset filenames are content-hashed. No runtime AI, tracking, external calls or GPU server is required by visitors. Offline generation ran locally on CPU using the MIT-licensed LivePortrait human models; attribution is stored with the assets.

The existing feathered oval mask softens the portrait. All pages include a skip link, labelled navigation and visible keyboard focus.

Design references supplied by Valerio: [Lynn Fisher](https://lynnandtonic.com/), [Jack McDade](https://jackmcdade.com/), [Tim Rodenbröker](https://timrodenbroeker.de/), and [Ahmed Dahbi](https://dahbiahmed.com/). No source code or creative assets were copied from these sites.
