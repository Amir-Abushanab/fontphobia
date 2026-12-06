# fontphobia

## 0.10.1

### Patch Changes

- [#32](https://github.com/Amir-Abushanab/fontphobia/pull/32) [`5a486b6`](https://github.com/Amir-Abushanab/fontphobia/commit/5a486b6e07f11e7b75203648f2c767081cc1c362) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - A crawl waits for a late largest-contentful-paint entry before recording a page as led by text. It read the entries 100 ms after the page's images were decoded, and on a slow machine the entry for an image can arrive after that, so a page led by a photo could be recorded as led by text and `auto --allow inline-core` could give fonts the large allowance there. When the entries say text and the layout says an image is the largest thing on screen, the visit now waits up to a second for the image's entry. Seen on macOS CI.

## 0.10.0

### Minor Changes

- [#31](https://github.com/Amir-Abushanab/fontphobia/pull/31) [`c8f624b`](https://github.com/Amir-Abushanab/fontphobia/commit/c8f624bd5803f9ffe76b830150c403ff1f0c8096) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `extraText` in the config declares text the crawl can't see. A script that adds text after the page has loaded (a weather label's "9°C" after a fetch) leaves characters the audit never records: the plan treats them as unused, they land in the extended file, and the page downloads that whole file for one character. `extraText: { '/': '°C' }` counts the text as drawn on that page, by path, glob or `'*'`, in every face the page draws or in the families you name (`{ '/': { 'Geist Mono': '°C' } }`), so the core choice can put its characters in core. `build` and `verify` read it; a pattern or family that matches nothing the audit saw is reported.

- [#31](https://github.com/Amir-Abushanab/fontphobia/pull/31) [`c8f624b`](https://github.com/Amir-Abushanab/fontphobia/commit/c8f624bd5803f9ffe76b830150c403ff1f0c8096) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - After a write, `build` runs the project's own formatter over the files it touched, so a format check in CI passes without a second command.
  
  What fontphobia writes can't be formatted in advance: oxfmt, Prettier and Biome each wrap the same long `unicode-range` differently, by the project's print width, quotes and indentation, and a rewritten `document.fonts.load()` call is one long line. The formatter used is the one the project declares in a package.json (or has a config file for) and has installed, at the project root or above it in a workspace: oxfmt, Prettier, Biome or dprint. Nothing is downloaded, a project without one is left as written, and a file the formatter ignores or refuses is skipped. `--no-format`, or `format: false` in the config, turns it off.
  
  `revert` finds what fontphobia wrote after a formatter has been over it: a call broken over several lines, with a trailing comma added or grouping parentheses dropped, is still put back as it was.

- [#31](https://github.com/Amir-Abushanab/fontphobia/pull/31) [`c8f624b`](https://github.com/Amir-Abushanab/fontphobia/commit/c8f624bd5803f9ffe76b830150c403ff1f0c8096) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `pageWeights` in the config says how much each page counts when `coreThreshold: 'auto'` chooses core. The choice minimizes what all pages download together and counted every page once, so it would leave the home page fetching a 41.7 KB extended file for four characters to save 1.1 KB on each of 58 pages hardly anyone opens. `pageWeights: { '/': 20 }` counts the home page as twenty: by page path, glob or `'*'`, a whole number from 0 to 1000, default 1. `build` and `auto` read it, and the plan's list of pages that would download more than before points to it.

- [#31](https://github.com/Amir-Abushanab/fontphobia/pull/31) [`c8f624b`](https://github.com/Amir-Abushanab/fontphobia/commit/c8f624bd5803f9ffe76b830150c403ff1f0c8096) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - The plan says when a page would get heavier, and a plan made over an already split site is compared with the unsplit one.
  
  - **Pages that would download more than before.** A page pays for a whole extended file as soon as it draws one of its characters, and the core choice counts every page the same, so one page can end up loading more than it did unsplit. The plan now lists those pages, with the file and the characters that cause it, and `build --json` carries them as `heavier`.
  - **Before means before fontphobia.** Rerunning over a site an earlier build had split compared the new plan with that build's core files, and printed lines like "median 84.7 KB → 87.0 KB (-3% less)". The baseline is now each face's source file, the first column is headed `Before`, and a median that grows reads "3% more".
  - **Page counts in every plan.** Each split face records `pages: { drawn, coreOnly }`. Until now only `coreThreshold: 'auto'` reported how many pages load the core file alone, so a fixed share had no record of what it costs.

### Patch Changes

- [#31](https://github.com/Amir-Abushanab/fontphobia/pull/31) [`c8f624b`](https://github.com/Amir-Abushanab/fontphobia/commit/c8f624bd5803f9ffe76b830150c403ff1f0c8096) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `build` no longer undoes the project's formatter. It compared its marked block and the manifest with what it would write byte for byte, so once a formatter had wrapped a long `unicode-range` or put the manifest's short arrays on one line, every build reported an edit and `--write` put the unformatted text back. The block is now compared ignoring whitespace and the manifest by value. `check` and `verify` already read both by parsing them.

- [#31](https://github.com/Amir-Abushanab/fontphobia/pull/31) [`c8f624b`](https://github.com/Amir-Abushanab/fontphobia/commit/c8f624bd5803f9ffe76b830150c403ff1f0c8096) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `verify` and `check` accept `--ci`. The top-level help lists the flag, and a CI script that passed it to every command got "Unknown option" from the two commands it is most likely to run. Neither prompts, so the flag changes nothing there.

- [`c2a72d9`](https://github.com/Amir-Abushanab/fontphobia/commit/c2a72d9a30c2c82574185775704e89fe5dc9f297) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - An audit waits for each page's stylesheets to be applied before reading its text. A visit went on once no request was in flight, and a stylesheet can finish downloading before the page has applied it, so on a slow machine a visit could read the page in the browser's default font and report its text as drawn by a system font. Seen on Windows CI in the font-size sweep visits, which skip the scroll.

- [#31](https://github.com/Amir-Abushanab/fontphobia/pull/31) [`c8f624b`](https://github.com/Amir-Abushanab/fontphobia/commit/c8f624bd5803f9ffe76b830150c403ff1f0c8096) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `verify`, after a run on a site with live widgets and a 44,000 px essay:
  
  - **An unexplained font load names its character.** "Loaded, but the page uses none of its characters" was wrong when a script had added the text after the audit read the page. The message now looks at the text of the page as verify loaded it and names the characters the audit never recorded there, with the words around them, and says to declare them with `extraText`. When the text has none either, it says that: canvas text, or a script asking for the font.
  - **The walk down the page ends in the same state every time.** Each scroll stop was held for one frame, so which IntersectionObserver callback ran last depended on how fast the frames came, and a scroll-spy that keeps the last heading it saw left a label in a different place on each load. That was reported as a regression in text. Each stop is now held for two frames and a task, and so is the return to the top.
  - **A box that moved sideways at the same width says so,** instead of "width changed (shaping or advance widths)".
  - **Long pages are captured in strips.** A full-page screenshot is one GPU surface; past its largest size Chrome drew the top of the page again, so the lower part of a long page at 2× was compared with copies of the header, and the diff image showed the header 18 times.
  - **Pages that download more than before are called out** under the bytes table, where until now only the table's own numbers showed it.

## 0.9.1

### Patch Changes

- [#26](https://github.com/Amir-Abushanab/fontphobia/pull/26) [`bcedfe1`](https://github.com/Amir-Abushanab/fontphobia/commit/bcedfe121aa87f5883d169131a4b693369328e8c) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `.fontphobia/.gitignore` is written before anything else goes into `.fontphobia/`. It used to be written once the audit had finished, while the page-load cache (`.fontphobia/cache/visits/`) is written during the crawl. An audit that was interrupted or failed part-way, or one run with `--out-dir`, left the cache files where `git add -A` would commit them. `verify` likewise creates the file before writing diff images. Cache files a repository already tracks stay tracked: `git rm -r --cached .fontphobia/cache` untracks them.

## 0.9.0

### Minor Changes

- [#27](https://github.com/Amir-Abushanab/fontphobia/pull/27) [`d2ead2b`](https://github.com/Amir-Abushanab/fontphobia/commit/d2ead2bddca3c721875fbab9eca14972bb01d9ed) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `audit` loads fewer pages and waits less; `verify` compares a sample of pages, takes one screenshot per load instead of two, and writes smaller diff images. On principlestash.com (59 pages), an audit took 208 page loads and 87 s instead of 885 loads and 354–427 s, with the same plan: every file, unicode-range and size.
  
  - **Sampled sweep.** Every page is loaded once. The other viewport widths and the default-font-size sweep run on 2 pages of each section (pages under one parent path, with the same em-based media queries and text-scale meta). On the section's other pages, a width or size runs only when it drew something on a sample page that the page's first load didn't: a character, weight, axis value or feature in some face, a fallback, or a font file. `--full-sweep` loads every page every way, as before. The audit summary says how many loads were skipped.
  - **Images from other sites are fetched once per run.** Each page load is a fresh browser context with an empty cache, so a page showing 70 favicons from other sites downloaded all 70 again on every load, and its load event waited for the slowest: 5–6 s per load on principlestash.com's articles. They are now kept in memory (up to 256 MB) and served with the same status, headers and bytes; pages still load every image, so layout and alt text don't change. `verify` does the same for its before and after loads.
  - **The page-load cache keeps one file per page** (`.fontphobia/cache/visits/`): 59 files instead of 884 on that site. Earlier cache files are removed on the next audit.
  - **Diff images keep only the rows near a difference,** with a blue line where unchanged rows were cut, and the report gives their position on the page. On images from a real run this is 3 to 6 times less disk (604 MB to about 193 MB).
  - **A page load no longer waits for images from other sites below the fold.** Text and styles don't depend on them; an image on screen is still waited for, since it can be the largest contentful paint. The largest-contentful-paint check (100 ms) runs only on default-font-size loads, the only ones `usage.json` keeps.
  - **`verify` compares a sample of pages:** 2 per section, plus the pages needed so every face is compared drawing each class of character (ASCII, accented Latin, CJK, other) and with each of its files (core, extended, rest), plus config pages. `--all-pages` compares every page, as before. On principlestash.com: 8 of 59 pages, 64 comparisons, 261 s; all 59 pages had taken about an hour.
  - **`verify` takes one full-page screenshot per load.** The screenshot of the page as it loaded, before painting it again, only fed the note about pixels a late font file leaves behind; it is now behind `--as-loaded`. A capture took 13.6 s instead of 22.9 s on average there.

## 0.8.0

### Minor Changes

- [#24](https://github.com/Amir-Abushanab/fontphobia/pull/24) [`3f82b91`](https://github.com/Amir-Abushanab/fontphobia/commit/3f82b910bdbac546a320d931de48b91716d2af79) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - The CLI shows its progress and explains each step.
  
  - The default command starts with the fontphobia wordmark and the version in a terminal (the version line alone in CI logs and pipes), so a run of an old version is easy to spot.
  - In a terminal outside CI, `audit`, `verify`, `auto` and the default command ask the npm registry for the latest version in the background (one request, 2 s timeout) and print `fontphobia 0.7.0 is out; this run is 0.1.1` with the `dlx` command for the package manager in use. For a pnpm run of a release under a week old it adds what to do when `minimumReleaseAge` refuses it: run it from outside the project with `--cwd` (the publish date is fetched only when a newer version exists). `FONTPHOBIA_NO_UPDATE_CHECK=1` or `NO_UPDATE_NOTIFIER=1` turns it off.
  - The default command runs in three headed steps (Audit, Plan, Verify), each with a line on what it does. In a terminal a status line shows a spinner while the site builds and a progress bar while pages are found, loaded and compared.
  - After the audit it says what the page loads were: for example `36 page loads (9 per page): 4 viewport widths (360, 768, 1280, 1920 px), then the browser's default font size set to 9 and 72 px`, and how many came from the cache. The report says "page loads" where it said "visits".
  - The plan table has a `Saved` column with each face's percentage. The final line gives the median font bytes per page before and after.
  - In a terminal the opt-ins are a checklist (↑/↓, space, enter) with their measured savings and what each changes. Picking any plans again and shows the new median before the write question. With `--ci`, `--write`, `--allow`, `CI` set or no terminal nothing is asked and the opt-ins are listed as before.
  - Edits are shown as a line diff: kept lines as context, a changed line as its removal and its addition, long `unicode-range` values shortened to their first ranges and a count.
  - Reports are colored in a terminal. `NO_COLOR`, `FORCE_COLOR` and the new `--no-color` flag control it.
  - An unknown command fails with the closest command name (`Did you mean verify?`) instead of "Unused args". `fontphobia help` works like `--help`, which now lists examples and drops the `(default: true)` noise on `--no-*` flags.

## 0.7.0

### Minor Changes

- [#22](https://github.com/Amir-Abushanab/fontphobia/pull/22) [`5a3ad12`](https://github.com/Amir-Abushanab/fontphobia/commit/5a3ad1264dd8b224fe04691a3c93565c278a387c) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `auto --allow inline-core` decides how much font the stylesheet may hold from each face's `font-display` and from what leads each page.
  
  - With `block` (or `auto`, the default), text was hidden until the font arrived anyway: embedded, it showed as soon or sooner and shifted the layout less. So when every crawled page's largest contentful paint is text, the stylesheet may hold up to 96 KB of core files.
  - A page led by an image keeps 16 KB: a hero photo that would have painted before the stylesheet arrived waits for it (a 29 KB photo showed at 1.0 s instead of 0.5 s).
  - With `swap`, `fallback` or `optional`, pages painted text in a fallback font early and embedding takes that away, so the limit stays 16 KB. So does a run without `--crawl`.
  
  The total counts every face embedded, smallest first, and the report says why a core stays a file. `audit` and `auto --crawl` now record each page's largest contentful paint (`text` or `image`) as `lcp` in `usage.json`.
  
  `inlineCoreMax` takes `{ block, swap }` in bytes; a number sets both. In 0.6.0 it was a limit per file.

## 0.6.0

### Minor Changes

- [#20](https://github.com/Amir-Abushanab/fontphobia/pull/20) [`a70bd83`](https://github.com/Amir-Abushanab/fontphobia/commit/a70bd832aa3ddcbf9c47bead2aacb55f71a4fbd5) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `auto --allow inline-core` leaves a core file above 16 KB as a file. The stylesheet it goes into blocks rendering, so every byte in it delays the first paint: measured on a 1.6 Mbit/s link, 91 KB of core files there made it 0.95 s later. `inlineCoreMax` in the config sets the limit in bytes. The report also notes a face with `font-display: swap` or `fallback` whose core it embeds, since its pages used to paint text in a fallback font while the font loaded.
  
  The README compares fontphobia with subfont, glyphhanger, cn-font-split and the subsetting libraries.

### Patch Changes

- [#20](https://github.com/Amir-Abushanab/fontphobia/pull/20) [`a70bd83`](https://github.com/Amir-Abushanab/fontphobia/commit/a70bd832aa3ddcbf9c47bead2aacb55f71a4fbd5) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - The agent skill shipped with the package covers what 0.5.0 added: where the three `auto` opt-ins apply and what each costs, the note `verify` prints when a fresh paint changed pixels, CFF fonts being renamed, and the symbol-with-neighbours entries a new audit adds to `usage.json`.

## 0.5.0

### Minor Changes

- [#18](https://github.com/Amir-Abushanab/fontphobia/pull/18) [`357ebf0`](https://github.com/Amir-Abushanab/fontphobia/commit/357ebf00452d4e10e304f31d273be385217b667d) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Three opt-ins for `fontphobia auto`, each changing what a page loads and so off by default. `allow: [...]` in the config takes them too. `build` does not apply them.
  
  - `--crawl --allow add-preloads` preloads the core file of each face a page draws, where the page has no preload of it.
  - `--crawl --allow prefetch-extended` adds a `<link rel="prefetch">` of an extended file to the pages that don't need it, when another page does. A visitor who goes on to that page finds the file cached. Every visitor downloads it once.
  - `--rules linked --allow inline-core` puts the core file of a face every page draws into the linked stylesheet as a `data:` URL, which saves its request. `verify` counts those bytes in each page's total.
  
  The first two need the crawl, because reading the built text can't tell which faces a page draws.
  
  `--allow to-local` is now refused as an unknown opt-in. It was accepted and did nothing.

- [#18](https://github.com/Amir-Abushanab/fontphobia/pull/18) [`357ebf0`](https://github.com/Amir-Abushanab/fontphobia/commit/357ebf00452d4e10e304f31d273be385217b667d) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - CFF fonts (`.otf` with PostScript outlines) under the OFL with a Reserved Font Name are now subset. The rename the license requires is written into the CFF table as well as the name table; before, such a font was left as it was with an error. A renamed font's unique ID (name ID 3) no longer keeps the reserved name either.

### Patch Changes

- [#18](https://github.com/Amir-Abushanab/fontphobia/pull/18) [`357ebf0`](https://github.com/Amir-Abushanab/fontphobia/commit/357ebf00452d4e10e304f31d273be385217b667d) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - The shaping check now sees a symbol together with the words on each side of it. A font can pick a glyph from what stands across a space: Inter draws a raised "±" or "×" between digits or capitals ("1 ± 2") and the plain one elsewhere. With the symbol in the extended file and the digits in core, the browser drew the plain one, and only `verify` caught it. `audit` now records such a symbol with its neighbours, so the plan moves it into core. The next `audit` adds these to `usage.json`.

- [#18](https://github.com/Amir-Abushanab/fontphobia/pull/18) [`357ebf0`](https://github.com/Amir-Abushanab/fontphobia/commit/357ebf00452d4e10e304f31d273be385217b667d) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `verify` compares each page after painting all of it again, and reports what that changed. When the extended file arrived after a page had already painted with the core file, Chrome could leave one edge pixel of a glyph a single level off, so a comparison differed on one load and matched on the next, and `verify` reported it as flaky on every run. The comparison no longer depends on the order the font files arrive in. Pixels the page showed before the fresh paint are listed in a note with their count and size, because a visitor can get them too; they do not fail the run.

## 0.4.1

### Patch Changes

- [#16](https://github.com/Amir-Abushanab/fontphobia/pull/16) [`77107a7`](https://github.com/Amir-Abushanab/fontphobia/commit/77107a75850ac04681acf185704ca24ddf9a282e) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - The automatic core choice compares candidates by compressed size. It compared uncompressed sizes
  before, which made a larger core look more expensive than it is: a larger file compresses better.

- [#16](https://github.com/Amir-Abushanab/fontphobia/pull/16) [`77107a7`](https://github.com/Amir-Abushanab/fontphobia/commit/77107a75850ac04681acf185704ca24ddf9a282e) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - The automatic core choice runs again after the shaping repair. The repair can move most of a script's letters into core and leave a few behind, and the pages that use those few then downloaded the whole extended file for them. They now go in core when that costs less. On a 48-page test site with four Greek and four Russian pages, the mean font download per page fell from 70.8 KB to 60.0 KB. The next `build --write` can therefore write different files; `check` keeps passing against the files already built.

## 0.4.0

### Minor Changes

- [#13](https://github.com/Amir-Abushanab/fontphobia/pull/13) [`5a0fcff`](https://github.com/Amir-Abushanab/fontphobia/commit/5a0fcffb95be1dd544d67bdfc804d35c77713e70) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `fontphobia auto` subsets the fonts of a built site inside its output directory. It edits no source file, writes no manifest and leaves nothing to commit; run it after every build. By default it reads the built text without a browser. `--crawl` measures each face in Chrome and writes the same files the default flow does.
  
  The split rules go in a `<style>` at the end of each page's `<head>`. The original `@font-face` rules stay as the fallback for pages without them, and the original fonts no longer download on pages that have them. A font whose pages would not download less is left alone. `--rules linked` (config `autoRules`) puts the rules in one cached stylesheet, `fontphobia.<hash>.css`, instead. Every run checks the written files and shaping without a browser and puts the output back if a check fails. `--verify` adds the pixel comparison.
  
  Every framework integration takes `auto: true` or `auto: 'crawl'`, which replaces its post-build `check`. The config's new `auto` key sets it for all of them, including the Next adapter.

- [#13](https://github.com/Amir-Abushanab/fontphobia/pull/13) [`5a0fcff`](https://github.com/Amir-Abushanab/fontphobia/commit/5a0fcffb95be1dd544d67bdfc804d35c77713e70) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `build` now chooses each font's core file by measurement. A character that pages use goes in core when that makes the font's pages download less in total, and in the extended file otherwise. Before, a character went in core only if at least half of the font's pages used it, so one accented letter on one page made that page download the whole extended file. The plan report lists what was put in core and how many pages then load only the core file.
  
  `coreThreshold` defaults to `'auto'`. A number from 0 to 1 keeps the fixed rule, and `coreThreshold: 0.5` is the old behavior. `build --core-threshold <auto|share>` sets it for one run. The next `build --write` after upgrading can therefore write different files; `check` keeps passing against the files already built.

### Patch Changes

- [#13](https://github.com/Amir-Abushanab/fontphobia/pull/13) [`5a0fcff`](https://github.com/Amir-Abushanab/fontphobia/commit/5a0fcffb95be1dd544d67bdfc804d35c77713e70) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `verify` no longer fails on rendering noise, and no longer clears a small real change as noise.
  
  Chrome's GPU rasterizer does not draw every load alike. Text between about 162 and 256 device pixels tall, such as a 94 px heading at 2×, comes out with a few edge pixels one level lighter or darker each time, whatever the font. On a machine that rasterizes on the GPU (a Mac, for one), `verify` compared how many pixels differed between the two sides with how many differed between two loads of one side. That cleared most of the noise as `flaky`, reported a regression in about one run in ten of a site with such a heading, and could clear a real change smaller than the noise.
  
  - Chrome rasterizes pages and 2D canvases on the CPU during `verify`, which draws the same pixels on every load. On the example site all 32 comparisons are now identical on the first load, and `verify` takes half as long.
  - A pixel difference at unchanged layout is loaded again and reported when it repeats: each pixel has to come out the same from the original fonts and from the new files on every load. The difference is confirmed once three loads in a row match the first exactly, and `verify` keeps loading, up to twelve times, while anything else on the page changes between loads.
  - When only part of a difference repeats, the report and the diff image show that part.

## 0.3.0

### Minor Changes

- [#9](https://github.com/Amir-Abushanab/fontphobia/pull/9) [`f1eb43c`](https://github.com/Amir-Abushanab/fontphobia/commit/f1eb43cf5114edc0943620f57e0660ae4f0f2d38) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - The package ships TypeScript declarations for `fontphobia` and every `fontphobia/<framework>` entry.

- [#9](https://github.com/Amir-Abushanab/fontphobia/pull/9) [`f1eb43c`](https://github.com/Amir-Abushanab/fontphobia/commit/f1eb43cf5114edc0943620f57e0660ae4f0f2d38) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - The package includes `dist/THIRD-PARTY-NOTICES.txt`, with the licenses of the bundled dependencies.

- [#9](https://github.com/Amir-Abushanab/fontphobia/pull/9) [`f1eb43c`](https://github.com/Amir-Abushanab/fontphobia/commit/f1eb43cf5114edc0943620f57e0660ae4f0f2d38) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `fontphobia.config` is validated. An unknown key or a value of the wrong type is an error that names the file and the key.

- [#9](https://github.com/Amir-Abushanab/fontphobia/pull/9) [`f1eb43c`](https://github.com/Amir-Abushanab/fontphobia/commit/f1eb43cf5114edc0943620f57e0660ae4f0f2d38) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `check` exits 1 when there is no `.fontphobia/manifest.json` to check against, and `check --url` exits 1 when a page can't be loaded. `--mode warn` reports both without failing. For a missing manifest, the framework integrations log a warning and let the build finish.

- [#9](https://github.com/Amir-Abushanab/fontphobia/pull/9) [`f1eb43c`](https://github.com/Amir-Abushanab/fontphobia/commit/f1eb43cf5114edc0943620f57e0660ae4f0f2d38) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `verify` counts every differing pixel. It used to skip pixels that were classified as anti-aliasing, which hid changes on glyph edges. A difference that shows on one load and not on a reload is reported as `flaky` and doesn't fail the run; Chrome on macOS sometimes draws the corners of form controls this way.

- [#9](https://github.com/Amir-Abushanab/fontphobia/pull/9) [`f1eb43c`](https://github.com/Amir-Abushanab/fontphobia/commit/f1eb43cf5114edc0943620f57e0660ae4f0f2d38) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - A font's license is read only from files that belong to the font. The project's own `LICENSE` and `package.json` no longer count.

- [#9](https://github.com/Amir-Abushanab/fontphobia/pull/9) [`f1eb43c`](https://github.com/Amir-Abushanab/fontphobia/commit/f1eb43cf5114edc0943620f57e0660ae4f0f2d38) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - The rename for an OFL Reserved Font Name is decided from the font's own family name instead of the CSS `font-family`, so a font declared under another CSS name is renamed too.

- [#9](https://github.com/Amir-Abushanab/fontphobia/pull/9) [`f1eb43c`](https://github.com/Amir-Abushanab/fontphobia/commit/f1eb43cf5114edc0943620f57e0660ae4f0f2d38) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - With `dist` and a build command both set, the site is built when the output is missing or stale, or with `--rebuild`. Before, setting `dist` meant the build never ran.

- [#9](https://github.com/Amir-Abushanab/fontphobia/pull/9) [`f1eb43c`](https://github.com/Amir-Abushanab/fontphobia/commit/f1eb43cf5114edc0943620f57e0660ae4f0f2d38) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `build --write` is all or nothing. If a write fails, the files already written are restored.

- [#9](https://github.com/Amir-Abushanab/fontphobia/pull/9) [`f1eb43c`](https://github.com/Amir-Abushanab/fontphobia/commit/f1eb43cf5114edc0943620f57e0660ae4f0f2d38) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - A `--cwd` that isn't a directory is an error.

- [#10](https://github.com/Amir-Abushanab/fontphobia/pull/10) [`6f6fc95`](https://github.com/Amir-Abushanab/fontphobia/commit/6f6fc95ab3394f5331ad2c66f1346a891246fd09) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - The package ships an agent skill, `skills/fontphobia/SKILL.md`, which coding agents can load through TanStack Intent. It covers the commands, the config, the opt-ins, the integrations and how to read `check` and `verify`.

### Patch Changes

- [#9](https://github.com/Amir-Abushanab/fontphobia/pull/9) [`f1eb43c`](https://github.com/Amir-Abushanab/fontphobia/commit/f1eb43cf5114edc0943620f57e0660ae4f0f2d38) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `audit --url` and `check --url` crawl sites served under a path prefix, such as a GitHub Pages project site. They used to visit only the home page.

- [#9](https://github.com/Amir-Abushanab/fontphobia/pull/9) [`f1eb43c`](https://github.com/Amir-Abushanab/fontphobia/commit/f1eb43cf5114edc0943620f57e0660ae4f0f2d38) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `check --url` uses the config's `pages`, `ignore` and `auth`.

- [#9](https://github.com/Amir-Abushanab/fontphobia/pull/9) [`f1eb43c`](https://github.com/Amir-Abushanab/fontphobia/commit/f1eb43cf5114edc0943620f57e0660ae4f0f2d38) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - The framework integrations read `check` settings from a config that imports `defineConfig`. The Astro integration reads the config's `check` key.

- [#9](https://github.com/Amir-Abushanab/fontphobia/pull/9) [`f1eb43c`](https://github.com/Amir-Abushanab/fontphobia/commit/f1eb43cf5114edc0943620f57e0660ae4f0f2d38) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Static `check` decodes every HTML named character reference, leaves out `<title>`, and no longer stops on an out-of-range numeric reference.

- [#9](https://github.com/Amir-Abushanab/fontphobia/pull/9) [`f1eb43c`](https://github.com/Amir-Abushanab/fontphobia/commit/f1eb43cf5114edc0943620f57e0660ae4f0f2d38) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - The Adobe Fonts report and `apply-kit --check` read the characters the pages use. They treated the recorded ranges as literal text, so the report always said the pages fit Adobe's Default character set.

- [#9](https://github.com/Amir-Abushanab/fontphobia/pull/9) [`f1eb43c`](https://github.com/Amir-Abushanab/fontphobia/commit/f1eb43cf5114edc0943620f57e0660ae4f0f2d38) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - Reserved Font Names written without quotes are recognized.

- [#9](https://github.com/Amir-Abushanab/fontphobia/pull/9) [`f1eb43c`](https://github.com/Amir-Abushanab/fontphobia/commit/f1eb43cf5114edc0943620f57e0660ae4f0f2d38) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - A `//` comment inside `@font-face` in a Sass or Less file no longer stops the build.

- [#9](https://github.com/Amir-Abushanab/fontphobia/pull/9) [`f1eb43c`](https://github.com/Amir-Abushanab/fontphobia/commit/f1eb43cf5114edc0943620f57e0660ae4f0f2d38) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `build` matches a face to its `@font-face` rule by descriptors before line number. A face it can't match after the stylesheet changed is reported and left unwritten.

- [#9](https://github.com/Amir-Abushanab/fontphobia/pull/9) [`f1eb43c`](https://github.com/Amir-Abushanab/fontphobia/commit/f1eb43cf5114edc0943620f57e0660ae4f0f2d38) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - A face that fails to plan or build is reported and skipped. The other faces are still built.

- [#9](https://github.com/Amir-Abushanab/fontphobia/pull/9) [`f1eb43c`](https://github.com/Amir-Abushanab/fontphobia/commit/f1eb43cf5114edc0943620f57e0660ae4f0f2d38) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - The throwaway build copy includes every workspace package's `node_modules`, git submodules, and the build outputs of the workspace packages the project depends on. A project that its repository ignores is copied directly.

- [#9](https://github.com/Amir-Abushanab/fontphobia/pull/9) [`f1eb43c`](https://github.com/Amir-Abushanab/fontphobia/commit/f1eb43cf5114edc0943620f57e0660ae4f0f2d38) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `verify --baseline worktree` accepts fontphobia's own `document.fonts.load` edits, and copies `.env` files into the worktree.

- [#9](https://github.com/Amir-Abushanab/fontphobia/pull/9) [`f1eb43c`](https://github.com/Amir-Abushanab/fontphobia/commit/f1eb43cf5114edc0943620f57e0660ae4f0f2d38) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `subset` accepts text with one half of a mirrored pair, such as `a>b`, and option values that look like numbers, such as `--text 2024`.

- [#9](https://github.com/Amir-Abushanab/fontphobia/pull/9) [`f1eb43c`](https://github.com/Amir-Abushanab/fontphobia/commit/f1eb43cf5114edc0943620f57e0660ae4f0f2d38) Thanks [@Amir-Abushanab](https://github.com/Amir-Abushanab)! - `locales: ['zh-TW']` selects Traditional Chinese characters. `sr-ME` and `pa-PK` select their Latin and Arabic script sets.

## 0.2.0

2026-11-10

### Added

- `verify --mask` hides content that changes by itself between loads. `--ignore` skips pages and `--timeout` sets the page load limit. All three are also available in `fontphobia.config` (`verify.mask`, `verify.timeout`, `ignore`).
- Each `verify` example names its element with a CSS selector, so a regression on a large page can be located.

### Changed

- fontphobia keeps its files in `.fontphobia/` and runs builds in a throwaway copy of the project, with dependencies hard-linked.
- `audit` and `verify` reuse the last build in `.fontphobia/output` when it is newer than every source file, instead of rebuilding on each run.
- `check` ignores a `usage.json` that came from another audit. `verify` clears its old diff images.

### Fixed

- Font readiness checks (`document.fonts.load` and `document.fonts.check` in the site's code) wait for the browser's own font loads. Previously the page text was passed in, which fetched extended and rest files the page's fonts do not use.
- Astro builds work in the throwaway copy: dependencies' `.astro` files resolve to their real paths.

## 0.1.1

2026-11-04

### Fixed

- `verify` renders text with grayscale antialiasing and retries failed loads in a fresh browser.

## 0.1.0

2026-11-04

First release.

### Added

- `audit`, `build` (with `--write` and `revert`), `verify` and `check`, which subset fonts and compare rendering against the original.
- Providers and frameworks: Google Fonts (tighten, self-host), Fontsource (eject), manual faces, `next/font/google` and `next/font/local`, Astro fonts, `@nuxt/fonts`, and Adobe Fonts (`apply-kit`, experimental).
- Integrations: `fontphobia/vite`, `astro`, `nuxt`, `react-router`, `vitepress`, `docusaurus`, `eleventy`, `next`, `rsbuild`, `rspack` and `webpack`.
- `check` separates errors from warnings. Only rendering changes fail by default.
- The Adobe Fonts report covers kit bytes per page, unused styles, OpenType features, character set and `font-display`.

### Changed

- Dropping unused Google families and weights, and `next/font` or Astro weights, is reported by default. `--allow tighten` applies it.
- A face is matched to its `@font-face` rule by URL and descriptors, since providers serve one variable file for every weight.
- The glyphs named "X" and "o" are kept in every output because macOS looks them up for rendering.

### Fixed

- `verify` no longer fails on pixel-only differences that appear when the original is compared with itself.
