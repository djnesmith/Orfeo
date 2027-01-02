# Fork features

Read this before merging upstream. Every item must still work after the merge.

Branch: `main`. Base: `upstream/main` (Squarebow/Orfeo), forked at `6e7dd5e` (tag `v1.6.0`). Last synced with upstream `4b0e1fb` (v2.1.0 plus a README change).

As of v1.7.0 upstream builds macOS itself: `npm run dist:mac` makes an ad-hoc signed dmg and zip for Apple Silicon and Intel. As of v2.1.0 its native audio engine also runs on macOS (experimental, chosen in Settings › Audio), and `dist:mac` builds it first (`npm run native:build`). That needs CMake and Rust from `rustup`, because it compiles for both Apple Silicon and Intel; Homebrew's `rust` has only the Apple Silicon target, so `dist:mac` stops there. Without `rustup`, run a copy of `scripts/build-native-unix.mjs` cut down to Apple Silicon (point `root` at the repo, drop the `rustup target add` line, the `x86_64-apple-darwin` target and `buildFluid('x86_64')`), then `npm run build` and `npx electron-builder --mac dir --arm64 --publish never -c.mac.identity=- -c.directories.output=release/orfeo.noindex`. This gives only `mac-arm64/Orfeo.app`. Without `native/` files in the package Orfeo still works and uses its built-in JavaScript synth.

Typecheck: `npm run typecheck`. Tests: `npm test`. Build a Release Mac app (Apple Silicon):

```sh
npm ci
npm run dist:mac -- --publish never -c.directories.output=release/orfeo.noindex   # mac-arm64/ and mac/ (Intel), plus dmg and zip; --arm64 is ignored
ditto release/orfeo.noindex/mac-arm64/Orfeo.app /Applications/Orfeo.app
```

The output goes in a folder ending in `.noindex`, which Spotlight skips, so the dev build doesn't show in Spotlight or Alfred next to the installed app (David, 2026-11-10). `release/` is already in `.gitignore`. Plain `npm run dist:mac` still writes to `release/`, where Spotlight finds it.

## Features

Orfeo now follows upstream's Mac support (David, 2026-11-07): where upstream has its own version of a Mac change, take upstream's code as is, and don't port ours on top. There are no fork-only features right now. The four below are superseded by upstream; they stay listed so the next merge can check upstream kept them.

## 1. Hand-engine check ignores line endings — now in upstream (9c3dd44)

`scripts/check-hand-engine-version.mjs` turns CRLF into LF before hashing `src/utils/handAssignment.ts`, and upstream's `handAssignment.hash.json` now holds the LF hash. The v1.7.0 merge took upstream's version of the script.

- Check: `npm run check:hand-engine` exits 0.

## 2. Closing the window quits on macOS — now in upstream (d01b02e)

`window-all-closed` calls `app.quit()` on every platform. The v1.7.0 merge took upstream's line.

- Check: open Orfeo, click the red close button; the app leaves the Dock and `pgrep -f Orfeo.app` prints nothing.

## 3. macOS menu bar — now in upstream (d01b02e)

On macOS upstream builds the app, Edit and Window menus (ours had app and Edit only). Windows still gets `null`. None of these roles adds page-zoom shortcuts, so the app's own ⌘+/⌘- zoom stays the only one. The v1.7.0 merge took upstream's code.

- Check: the menu bar shows Orfeo, Edit and Window. Open Settings (Ctrl+,), type in "Search settings…", ⌘A then ⌘X empties it, ⌘V pastes it back. ⌘Q quits.

## 4. Mac icon — now in upstream (a48555d)

Upstream added `build/icon.icns` (the orange Orfeo mark on a dark rounded square) and points `mac.icon` at it. Our `public/icon.icns` (the bare orange mark on transparent) was no longer referenced, so the v1.7.0 merge removed it. It is still in git at `fda14d2` if wanted back.

- Check: after a build, the Dock shows the Orfeo mark, not the Electron atom.
