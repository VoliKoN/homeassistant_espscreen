# The VoliKoN fork: handover

Everything a new Claude session (or a person) needs to continue this fork without the conversations it came from.
Last written 2026-12-22. CLAUDE.md has the short rules; this file has the detail.

## 1. Purpose and status

The fork adds **Hebrew** to Tessera (ESP Screens): the screens draw Hebrew right to left, the app and editor are
translated, and the editor's UI turns right to left in Hebrew. Nevo runs the `hebrew-screen` branch on a Guition
screen. He confirmed on 2026-10-27 that the screen, the editor and the firmware preview all work.

State on 2026-12-22:

- `hebrew` is upstream `dev` of 2026-12-22 (after the 0.4.124 release) with the Hebrew work merged in.
- `hebrew-screen` is `hebrew` plus the fork-only changes, and its image is published (section 4).
- `main` mirrors upstream `main` 0.4.124, plus the handover files.
- The 2026-12-22 sync brought in about 1,380 upstream commits. 1,453 new Hebrew texts were translated (a draft).
- Since 2026-12-22 the app sets up new screens from this fork (section 3), so they get Hebrew without editing YAML.
- A Hebrew firmware build is checked by `fork-hebrew-firmware.yml` (section 5), because upstream's CI builds only
  the default language.
- `hebrew` also carries one upstream-worthy fix outside Hebrew: `components/smart_display/cover_tile.h` includes
  `<cstdint>` (upstream's CI clang failed `tests/test_tall_tile.cpp` without it on 2026-12-22).

No pull request has been opened upstream. Nevo decides if and when.

## 2. What the Hebrew work changed (branch `hebrew`)

Design decision, chosen by Nevo: **per-language**. Only a screen built with `LANGUAGE` `he` carries the Hebrew
letters and LVGL's BiDi, so no other screen pays any flash.

### Firmware

- `packages/core.yaml` (and `packages/features/large-title.yaml`, the large fonts of the 7-inch boards and up):
  - `SCRIPT_GLYPHS_HEBREW` holds the 27 letters plus maqaf, geresh, gershayim and ₪.
  - `SCRIPT_GLYPHS_NOTO` is `SCRIPT_GLYPHS_HEBREW` when `LANGUAGE.split("-")[0]` is `he`, otherwise empty.
  - `LVGL_BIDI` is 1 or 0 by the same test.
  - The build flags are `-DLV_USE_BIDI=${LVGL_BIDI}` and `-DLV_BIDI_BASE_DIR_DEF=LV_BASE_DIR_AUTO`. Each label
    takes its direction from its first strong letter, so Hebrew reads right to left and English left to right.
  - The five text fonts (headline, watch_value, label, sublabel, sublabel_big) each get one more `extras` entry:
    `${FONT_DIR}/NotoSansHebrew-<weight>.ttf` with `glyphs: ["${SCRIPT_GLYPHS_NOTO}"]`, at Roboto's weight for
    that font (400, 500 or 700). The tile-name font (`label`) takes its Roboto weight from the look
    (`TILE_NAME_FONT_FILE`), so its Hebrew comes from `TILE_NAME_HEBREW_FONT_FILE`, set beside it in
    `packages/looks/standard.yaml` (700) and `compact.yaml` (500).
  - A new text font upstream adds needs the same extra. `tests/test_script_glyphs.py` checks the five in core.yaml;
    check `grep -rl 'SCRIPT_GLYPHS}"' packages` for fonts in other files after every sync.
- `fonts/NotoSansHebrew-400/500/700.ttf` are subsets of about 5 KB each, cut to exactly those letters, with
  `fonts/NotoSansHebrew-OFL.txt` as the licence.
  - To rebuild them, take Noto Sans Hebrew (OFL, Google Fonts) at weights 400, 500 and 700, for example with
    `fontTools.varLib.instancer` on the variable font.
  - Then run `pyftsubset` on each with `--text` set to the letters above.
  - `tests/test_script_glyphs.py` checks that every letter is present.
- **Layout stays left to right.** Only text direction is RTL. A mirrored layout on the physical screen was scoped
  but never built (section 7).

### App (screen_manager)

- `screen_manager/app/drawn_text.py` adds a `'hebrew'` entry to `SCRIPT_GLYPHS` (it lived in `header_bar.py`
  before; `header_bar` re-exports it). `clean_text` drops characters the
  screen's fonts lack, and drops niqqud.
- `screen_manager/translations/he.json`:
  - It covers every text, about 4,880 on 2026-12-22.
  - Its `_meta` is `name` עברית, `english` Hebrew, `script` hebrew, `plural` one_other, `clock` 24, and `checked`
    false.
  - It is a machine-made draft. `checked` stays false until a Hebrew speaker reviews it all.
  - The scripts that first assembled it are gone, so **the JSON file itself is the source**.
- `screen_manager/CHANGELOG.md` has Hebrew lines under `## Unreleased`.
- `docs/TRANSLATING.md` has a Hebrew row, a paragraph on how the letters get in, and Hebrew in the `one_other` row
  of "Plurals" (a test reads that row).

### Editor (web/)

- `web/src/i18n.ts`:
  - `RTL_SCRIPTS`, `isRtl` and `editorDir` are new.
  - `setEditorLanguage` sets `document.documentElement.dir`.
- `web/src/App.vue` is wrapped in Reka UI's `<ConfigProvider :dir="dir">`, so menus, selects and popovers follow
  the direction.
- CSS across `web/src` moved to logical properties: `inset-inline-*`, `margin-inline-*`, `padding-inline-*`,
  `text-align: start/end`. A new style must use logical properties too, or it breaks in RTL.
- The physical-to-logical conversion can be redone after a sync with a small script: in every `.css` file and every
  `<style>` block and static `style=""` attribute of `web/src`, turn `margin-left/right`, `padding-left/right`,
  `border-left/right`, the corner radii, `float`, `clear`, `text-align: left/right` and `left:`/`right:` into their
  logical forms, but leave `left`/`right` alone in a rule that also uses `translate` (centring with `left: 50%` and
  `translateX(-50%)` must stay physical). Positions set from JavaScript stay physical.
- `web/src/components/ui/Icon.vue` gives directional icons (arrows, chevrons, undo, redo, dock-left) the class
  `ui-icon-dir`. `web/src/styles/app.css` mirrors that class in RTL with `.ui-icon-dir:dir(rtl)`, next to the
  `.glass-ltr` rule below. (A merge once dropped both rules silently: check they are still there after a sync.)
- `Sidebar.vue` (and `Drawer.vue`, if upstream still has it) measure resizing from the opposite edge in RTL and swap the arrow keys.
- **Screen mockups stay LTR.** They are marked `dir="ltr"` with class `glass-ltr`, and `.glass-ltr :where(*)`
  sets `unicode-bidi: plaintext` so each label orders itself, as on the real screen. That covers:
  - DevicePage, FirmwarePreview, PageMap, AlertsView, the events AlertWizard, DoorbellView, SaverGlass and TileAnchor
  - A new mockup needs the same marking.
- The editor build output `screen_manager/app/static/` is committed with every `web/src` change.

### Firmware preview (WASM)

- `web/wasm/lv_conf.h` defines `LV_USE_BIDI 1` and `LV_BIDI_BASE_DIR_DEF LV_BASE_DIR_AUTO`.
- `web/wasm/preview_profiles.py` (`drawn()`) sets `SCRIPT_GLYPHS_NOTO` to the Hebrew letters, so the preview always
  has them (it was in `generate_host_ui.py` before upstream split it).
- CI's `preview.yml` rebuilds the WASM and commits it back as "Firmware preview: rebuilt for <sha>". It runs on a
  push to any branch that touches packages, components, fonts, web/wasm or `en.json`.
  - **Always pull before the next push.**
  - A Claude cloud session cannot build it locally, because the Emscripten download host is blocked there.

### Tests

`tests/test_script_glyphs.py` has a `HebrewLetters` class. It checks:
- the same letters in firmware and app
- a Noto extra at every font's weight
- letters and BiDi only for `he`
- translation files that say `script: hebrew`
- that Noto has every letter
- `clean_text`

### CI

`.github/workflows/ci.yml` has a cache key fix: the firmware caches include `${{ env.ImageOS }}` and the exact
Python version (`steps.python.outputs.python-version`). The cached CMake build stores the absolute path of ninja
under the hosted Python. When GitHub moved runners to a new image, the old cache pointed at a path that no longer
existed, which broke the fork's builds. Upstream may want this fix too.

## 3. Fork-only changes (branch `hebrew-screen`)

- `tools/generate_entries.py` has `REPO = 'https://github.com/VoliKoN/homeassistant_espscreen'` and
  `REF = 'hebrew-screen'`, and builds `RAW`, `FONT_DIR` and the default `GITHUB_REF` from them. `packages/*.yaml` and
  `checkout/*.yaml` are regenerated from it.
  - After every merge of `hebrew`, run `python3 tools/generate_entries.py`. The merge brings upstream's URLs back.
  - `packages/bridge.yaml` is not generated: it is kept by hand with the fork's URL and `GITHUB_REF: "hebrew-screen"`.
- **New screens build from this fork** (`screen_manager/app/core/release.py`):
  - `REPO` is the fork and `REF` is `hebrew-screen`. A screen set up in the app gets `url:` the fork and `ref:`
    hebrew-screen, so it has the Hebrew letters with no hand editing. The bridge (`firmware/bridge.py`) does the same.
  - `UPSTREAM` keeps upstream's URL for what only upstream has: its release assets, the ESP-IDF constraints
    (`firmware/environment.py`) and the prebuilt build caches (`build_cache.py`).
  - `from_repo(url)` accepts either address, so a screen whose YAML still names upstream is still one of the app's own
    (`firmware/profile_yaml.py`, `firmware/edits.py`).
  - `our_ref()` and the ref line of `set_branch` accept `hebrew-screen`, the app's own branch.
  - Nevo's Docker install sets no `SCREEN_CHANNEL`, so the app never moves an existing screen's `ref:` by itself.
    With `SCREEN_CHANNEL: main` it would point screens at the fork's `main`, which has no Hebrew: don't set it.
- Tests adapted to that: `tests/test_easy_package.py` and `tests/test_dev_channel.py` read `REPO`/`REF` instead of
  upstream and main, `tests/test_release_lint.py` accepts any owner in `FONT_URL`, and two tests of
  `tests/test_release_tool.py::TheCandidate` (`test_every_published_entry_fetches_from_the_candidate`,
  `test_the_candidate_commit_is_head_with_the_entries_pointed`) are skipped: the fork makes no releases.
- `screen_manager/config.yaml` keeps upstream's name ("Tessera Screen Manager (dev)") and version. A rename broke
  tests, so it was reverted.
- `.github/workflows/fork-image.yml` publishes the image (section 4).
- `.github/workflows/preview.yml` gets `actions: write`. When it rebuilt a stale preview on `hebrew-screen`, it
  starts `fork-image.yml` with `gh workflow run`, because a push made with `GITHUB_TOKEN` starts no workflow.
- `.github/workflows/fork-hebrew-firmware.yml` builds the Guition and the CYD with `LANGUAGE: "he"` on the add-on's
  ESPHome (section 5).
- Upstream's AGENTS.md says packages must fetch a commit or a release, never a branch. The fork knowingly breaks that
  rule: its screens follow `hebrew-screen`, so a push there reaches them at their next build.

## 4. How Nevo runs it

Docker Compose on a Raspberry Pi, next to a Home Assistant container. Not as a Home Assistant add-on. The service,
roughly:

```yaml
  esp-screens:
    image: ghcr.io/volikon/homeassistant_espscreen:hebrew   # was ghcr.io/maxgramser/homeassistant_espscreen:latest
    pull_policy: always
    network_mode: service:homeassistant
    volumes:
      - ./esphome:/config     # the screens' own YAML lives here
      - ./data:/data
    environment:
      SCREEN_DEV: "1"
```

The screen's language is chosen in the app's screen settings. With `he.json` in the image, Hebrew is in the list.

### The published image

`fork-image.yml` runs on a push to `hebrew-screen` that touches `screen_manager/**`, or by hand. It builds amd64 and
arm64 to `ghcr.io/volikon/homeassistant_espscreen` with four tags:

| Tag | Meaning |
|---|---|
| `hebrew` | newest build |
| `<app version>-hebrew` | newest build on that app version |
| `<app version>-hebrew.<run number>` | one build, to pin or roll back to |
| `sha-<commit>` | one commit |

It first checks the WASM preview is current. If it is stale, it publishes nothing and `preview.yml` restarts it
after the rebuild.

The package is **public** (made public by Nevo on 2026-11-23), so the Pi pulls it without logging in.

Update on the Pi: `docker compose pull && docker compose up -d`.

## 5. CI on the fork

- `ci.yml` runs on a push to `main` and by hand, with no nightly build. By hand
  (`gh workflow run ci.yml --ref hebrew-screen`) it runs the `checks` job and the `firmware (sample)` job: the four
  boards of `SAMPLE` in `tools/profiles.py`. A push to `main` builds every board, which takes three to four hours.
  Everything builds with the app's ESPHome alone; the old `min_version` and newest-ESPHome jobs are gone.
- None of upstream's CI builds a screen in Hebrew. `fork-hebrew-firmware.yml` does: the Guition (16 MB) and the CYD
  (4 MB, the tightest flash) with `LANGUAGE: "he"`, on a push to `hebrew-screen` that touches packages, components or
  fonts, or by hand (`gh workflow run fork-hebrew-firmware.yml --ref hebrew-screen`).
- `preview.yml` now hands its commit to `web/wasm/land.py`, which lands it on the branch's current head.
- A Claude cloud session cannot compile firmware: the ESP-IDF download host (dl.espressif.com) is blocked there.
  `esphome config` works locally and catches YAML and substitution errors; the compile itself is CI's.
- GitHub rejects a workflow with a duplicate YAML key, which PyYAML accepts silently. Before pushing a workflow edit,
  load it with a duplicate-key-checking loader (a 10-line `yaml.SafeLoader` subclass whose `construct_mapping`
  raises on repeats).
- When the fork's CI failed in the past, the cause was usually upstream `dev` itself. To prove that, push upstream
  `dev` unchanged to a temporary branch and run CI there (`ci-baseline-dev` was that).

## 6. Working from a Claude cloud session

What works:
- `git` over HTTPS to the fork, once the Claude GitHub App is installed on the fork with write access.
- `gh api repos/VoliKoN/homeassistant_espscreen/...` (REST, repository-scoped).
- `gh workflow run`, `gh run view`, and job logs via `gh api repos/.../actions/jobs/<id>/logs`.

What is blocked:
- GitHub GraphQL. So `gh pr`, `gh repo view` and some `gh run` fields fail. Use `gh api` REST.
- `ghcr.io`. So the published image can't be pulled or inspected from a session.
- User-level API paths, such as package visibility, and branch deletion through the API.
- The Emscripten download host. Let CI's `preview.yml` rebuild the preview.
- The ESP-IDF download host. `esphome config` works, `esphome compile` doesn't.

Local Python tests: in the cloud container about 16 tests fail and 41 error on clean upstream `dev` too (no C
toolchain for some, `tests/test_pictures.py`, `test_storage_link.py`, `test_progressive.py`, `test_fat_volume.py`).
Compare against a worktree of `upstream/dev` before you blame the fork. `test_layout_audit.py` and
`test_plugin_module.py::SameNumber` fail until `preview.yml` has rebuilt the preview. Install `aiohttp` and
`pytest-xdist`, then `python3 -m pytest tests -q -n 2 --deselect tests/test_pictures.py`. Run the editor with
`cd web && npm ci && npm test && npm run build`.

To look at the editor in Hebrew: start the app with `SCREEN_DEV=1 HA_TOKEN_FILE=<any file> SCREEN_DATA=<empty dir>
HA_API=http://127.0.0.1:9/api python3 server.py` in `screen_manager/app` (it serves without a Home Assistant), and
open http://127.0.0.1:8099/ with Playwright at locale `he-IL`.

## 7. Open items and ideas

Still with Nevo:
- **Old branches**: delete `ci-hebrew-long` and `ci-baseline-dev`.

To do:
- **Sync with upstream** now and then. Use `.claude/skills/sync-upstream`.

Waiting for Nevo:
- **RTL layout on the physical screen**: page order, swipe direction, mirrored tiles, and the top bar. Only scoped.
  It waits for Nevo's go-ahead and his choice of swipe direction. It would touch `core.yaml` and `components/`
  (LVGL `base_dir` on the screen, plus mirrored grid placement), so it is a sizable firmware change.
- **Page visibility as Home Assistant entities**: an entity per page (shown or hidden) and a "current page" select,
  for a dynamic screen. For example, show the washer page while it runs, or bus and weather pages before work.
  Discussed on 2026-10-27, and Nevo said "no changes for now".
- **Review of the Hebrew translation** by a Hebrew speaker, then `"checked": true` in `he.json` `_meta`.
- **An upstream pull request** from `hebrew`, only when Nevo asks.
