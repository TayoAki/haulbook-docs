# Changes in HaulBook Docs (HaulBook) relative to WordCraft

HaulBook Docs is a modified version of WordCraft by the ArtCraft team and contributors
(https://github.com/storytold/wordcraft), licensed MIT OR Apache-2.0. This file is the
statement of changes required by Apache-2.0 section 4(b). All changes are on the `haulbook` branch,
on top of upstream commit `56d7f3a`.

## Summary

- **ArtCraft marks removed** (as `docs/brand/LICENSE-brand.txt` requires of modified versions):
  `docs/brand/` deleted, with its rows in the attribution files; the About dialog's ArtCraft
  logo/mark, the getartcraft.com and Discord links, the title-bar/home/ribbon/backstage community
  (Discord) buttons and the Help-menu ArtCraft links are gone. The About text says, in plain
  text, "Based on WordCraft by the ArtCraft team (MIT OR Apache-2.0)" and keeps the upstream copyright.
  Upstream screenshots in `docs/images/` (which showed the marks) were deleted.
- **Product name**: user-visible strings (window title, About, messages, CLI help, web page title
  and loading text) say "HaulBook Docs" instead of "WordCraft". Crate, package and binary names are unchanged
  (`wordcraft-cli`); the HaulBook build copies the CLI binary to `haulbook-docs-cli`. Strings whose wording changed
  fall back to English in other interface languages (their catalog keys changed).
- **App id**: `ai.storyteller.wordcraft` → `com.haulbook.docs` everywhere (code, packaging, icon file names).
- **Host-mode postMessage prefix**: `wordcraft:` → `haulbook-docs:` (`haulbook-docs:ready`, `:open`, `:save`,
  `:dirty`, `:failed`, …). The page command API object (`window.wordcraft`) is unchanged.
- **Icons**: new original HaulBook SVG app icon (`assets/app-icon/wordcraft.svg`), with every
  PNG/ICO/ICNS in `assets/app-icon/` re-rendered from it (rsvg-convert + Pillow), replacing the
  upstream icon artwork.
- **LaTeX export**: the first line of exported .tex files says "Written by HaulBook Docs" instead of naming WordCraft and getartcraft.com (`crates/formats/src/latex.rs`).
- **Help ribbon**: the Discord and "Check for Updates…" buttons are removed.
- **NOTICE / README**: NOTICE names HaulBook Docs as a modified version of WordCraft; README rewritten for
  HaulBook (upstream community/brand sections removed, build notes kept).
- Not changed: packaging scripts other than the app-id rename (installers, metainfo and launcher
  scripts may still name the upstream project), `.github/`, internal docs under `docs/`, code
  comments, and upstream library code fetched from storytold/craft-libs.

- **Built-in colour theme renamed** (craft-libs `craft-theme`, vendored): the shared library's suite theme
  "ArtCraft" (id `craft.artcraft`) is now "HaulBook" (id `craft.haulbook`, `themes/haulbook.json`; same colours),
  so the upstream brand name no longer shows in Preferences › Appearance. Only that crate is replaced, through
  `[patch."https://github.com/storytold/craft-libs"] craft-theme = { path = "vendor/craft-theme-patched" }`
  in `Cargo.toml`; it is a copy of craft-libs `crates/theme` at `21804e1e` with the theme file, its id,
  `SUITE_DEFAULT` and the embedded-file entry renamed, and workspace keys written out. A user's saved choice
  of the old id falls back to the default (this theme).

## Files changed (git name-status against upstream)

```
M	ATTRIBUTION.md
A	CHANGES-HAULBOOK.md
M	NOTICE
M	README.md
M	apps/wordcraft-cli/src/main.rs
M	apps/wordcraft-cli/tests/it/mcp_roots.rs
M	apps/wordcraft-web/index.html
M	apps/wordcraft-web/src/host.rs
M	apps/wordcraft-web/src/web.rs
M	apps/wordcraft/build.rs
M	apps/wordcraft/src/build_flavor.rs
M	apps/wordcraft/src/default_apps.rs
M	apps/wordcraft/src/main.rs
M	apps/wordcraft/src/native_menu.rs
M	apps/wordcraft/src/profile_root.rs
M	apps/wordcraft/tests/it/appimage_env.rs
M	assets/app-icon/README.md
D	assets/app-icon/hicolor/128x128/apps/ai.storyteller.wordcraft.png
A	assets/app-icon/hicolor/128x128/apps/com.haulbook.docs.png
D	assets/app-icon/hicolor/16x16/apps/ai.storyteller.wordcraft.png
A	assets/app-icon/hicolor/16x16/apps/com.haulbook.docs.png
D	assets/app-icon/hicolor/24x24/apps/ai.storyteller.wordcraft.png
A	assets/app-icon/hicolor/24x24/apps/com.haulbook.docs.png
D	assets/app-icon/hicolor/256x256/apps/ai.storyteller.wordcraft.png
A	assets/app-icon/hicolor/256x256/apps/com.haulbook.docs.png
D	assets/app-icon/hicolor/32x32/apps/ai.storyteller.wordcraft.png
A	assets/app-icon/hicolor/32x32/apps/com.haulbook.docs.png
D	assets/app-icon/hicolor/48x48/apps/ai.storyteller.wordcraft.png
A	assets/app-icon/hicolor/48x48/apps/com.haulbook.docs.png
D	assets/app-icon/hicolor/512x512/apps/ai.storyteller.wordcraft.png
A	assets/app-icon/hicolor/512x512/apps/com.haulbook.docs.png
D	assets/app-icon/hicolor/64x64/apps/ai.storyteller.wordcraft.png
A	assets/app-icon/hicolor/64x64/apps/com.haulbook.docs.png
D	assets/app-icon/hicolor/scalable/apps/ai.storyteller.wordcraft.svg
A	assets/app-icon/hicolor/scalable/apps/com.haulbook.docs.svg
M	assets/app-icon/nightly-provenance.json
M	assets/app-icon/wordcraft-1024.png
M	assets/app-icon/wordcraft-macos-512.png
M	assets/app-icon/wordcraft-nightly-1024.png
M	assets/app-icon/wordcraft-nightly.icns
M	assets/app-icon/wordcraft-nightly.ico
M	assets/app-icon/wordcraft-nightly.png
M	assets/app-icon/wordcraft.icns
M	assets/app-icon/wordcraft.ico
M	assets/app-icon/wordcraft.svg
M	crates/control-key/src/lib.rs
M	crates/doc/src/tests.rs
M	crates/docx/tests/it/bidi.rs
M	crates/docx/tests/it/bidi_runs.rs
M	crates/docx/tests/it/passthrough.rs
M	crates/engine/src/cmd/chart.rs
M	crates/engine/src/cmd/citations.rs
M	crates/engine/src/cmd/defaults.rs
M	crates/engine/src/cmd/smart_art.rs
M	crates/engine/src/cmd/view.rs
M	crates/engine/src/io.rs
M	crates/engine/src/io/safe_save.rs
M	crates/engine/src/packs.rs
M	crates/engine/src/sample.rs
M	crates/engine/src/session/lifecycle.rs
M	crates/engine/src/tests.rs
M	crates/engine/src/tests/bidi.rs
M	crates/engine/src/tests/typing.rs
M	crates/engine/src/tests_typing.rs
M	crates/engine/tests/it/odt_objects.rs
M	crates/fonts/src/word.rs
M	crates/formats/src/latex.rs
M	crates/formats/src/tests.rs
M	crates/layout/src/tests.rs
M	crates/layout/src/tests/bidi.rs
M	crates/mcp/src/backend/remote.rs
M	crates/mcp/src/lib.rs
M	crates/mcp/src/live.rs
M	crates/mcp/src/live/tests.rs
M	crates/mcp/src/server.rs
M	crates/mcp/src/tests/oracle.rs
M	crates/mcp/src/tools.rs
M	crates/pdf/src/metadata.rs
M	crates/pdf/src/tests.rs
M	crates/render/src/tests.rs
M	crates/ui-egui/build.rs
M	crates/ui-egui/src/agents.rs
M	crates/ui-egui/src/agents/tests.rs
M	crates/ui-egui/src/app/commands.rs
M	crates/ui-egui/src/backstage.rs
M	crates/ui-egui/src/backstage/home.rs
M	crates/ui-egui/src/backstage/pages.rs
M	crates/ui-egui/src/backstage/tests.rs
M	crates/ui-egui/src/canvas/tests.rs
M	crates/ui-egui/src/canvas/tests/markup.rs
M	crates/ui-egui/src/chrome.rs
M	crates/ui-egui/src/chrome/title_bar.rs
M	crates/ui-egui/src/credits.rs
M	crates/ui-egui/src/dialogs/set_default.rs
M	crates/ui-egui/src/dialogs/tests.rs
M	crates/ui-egui/src/file_dialogs.rs
M	crates/ui-egui/src/file_dialogs/tests.rs
M	crates/ui-egui/src/font_download.rs
M	crates/ui-egui/src/font_download/tests.rs
M	crates/ui-egui/src/i18n.rs
M	crates/ui-egui/src/i18n/audit.rs
M	crates/ui-egui/src/i18n/tests.rs
M	crates/ui-egui/src/keytips.rs
M	crates/ui-egui/src/language_packs.rs
M	crates/ui-egui/src/lib.rs
M	crates/ui-egui/src/options.rs
M	crates/ui-egui/src/options/tests.rs
M	crates/ui-egui/src/os_window.rs
M	crates/ui-egui/src/prefs.rs
M	crates/ui-egui/src/prefs/tests.rs
M	crates/ui-egui/src/print_page.rs
M	crates/ui-egui/src/printing.rs
M	crates/ui-egui/src/ribbon/review.rs
M	crates/ui-egui/src/ribbon/view.rs
M	crates/ui-egui/src/tests.rs
M	crates/ui-egui/src/tests/chrome.rs
M	crates/ui-egui/src/tests/dialogs.rs
M	crates/ui-egui/src/updates_ui.rs
M	crates/ui-egui/src/widgets/tests.rs
M	crates/ui-egui/src/windows.rs
M	crates/ui-egui/src/zotero.rs
M	crates/ui-egui/tests/flatpak_updates.rs
M	crates/validate/src/evidence_audit_tests.rs
M	crates/zotero/src/bridge.rs
M	crates/zotero/src/fields.rs
M	crates/zotero/src/lib.rs
M	crates/zotero/src/peer.rs
D	docs/brand/LICENSE-brand.txt
D	docs/brand/artcraft-logo-white.png
D	docs/brand/artcraft-logo-white.svg
D	docs/brand/artcraft-logo.png
D	docs/brand/artcraft-logo.svg
D	docs/brand/artcraft-mark-black.png
D	docs/brand/artcraft-mark-black.svg
D	docs/brand/artcraft-mark.png
D	docs/brand/artcraft-mark.svg
D	docs/images/backstage.png
D	docs/images/dark.png
D	docs/images/design.png
D	docs/images/hero.png
D	docs/images/layout.png
D	docs/images/references.png
D	docs/images/review.png
M	docs/releasing.md
M	docs/spelling-dictionaries.md
M	packaging/freebsd/package.sh
M	packaging/icons.sh
R090	packaging/linux/ai.storyteller.wordcraft.desktop	packaging/linux/com.haulbook.docs.desktop
R094	packaging/linux/ai.storyteller.wordcraft.metainfo.xml.in	packaging/linux/com.haulbook.docs.metainfo.xml.in
R100	packaging/linux/ai.storyteller.wordcraft.mime.xml	packaging/linux/com.haulbook.docs.mime.xml
M	packaging/linux/flatpak-bundle.sh
R092	packaging/linux/flatpak/ai.storyteller.wordcraft.bundle.yml	packaging/linux/flatpak/com.haulbook.docs.bundle.yml
R091	packaging/linux/flatpak/ai.storyteller.wordcraft.yml	packaging/linux/flatpak/com.haulbook.docs.yml
M	packaging/linux/nightly-tar-launch-test.sh
M	packaging/linux/nightly-tar-launch.sh
M	packaging/linux/package.sh
M	packaging/macos/Info.plist.in
M	packaging/macos/nightly-lib.sh
M	packaging/macos/nightly_plist.py
M	packaging/macos/nightly_plist_tests.py
M	packaging/macos/nightly_sign_tests.py
M	packaging/nightly-icons.py
M	packaging/web/README.md
M	packaging/windows/nightly-package-tests.ps1
M	packaging/windows/nightly.ps1
```
