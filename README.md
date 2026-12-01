# ShotNamer

A lightweight macOS menu-bar app that gives your screenshots meaningful names, fully on-device.

| Before | After |
|---|---|
| `Screenshot 2026-11-28 at 9.23.06 PM.png` (VS Code) | `AuthService.swift – refreshToken().png` |
| `Screenshot 2026-11-28 at 9.24.10 PM.png` (Terminal) | `npm test – 3 Failed.png` |
| `Screenshot 2026-11-28 at 9.25.42 PM.png` (traceback) | `KeyError – main.py – 'user_id'.png` |
| `Screenshot 2026-11-28 at 9.26.03 PM.png` (GitHub) | `shop-api PR #482 – Fix login redirect loop.png` |
| `Screenshot 2026-11-28 at 9.27.15 PM.png` (web page) | `IndiGo Booking Confirmation.png` |

## How it works

1. **Detects real screenshots.** It watches the folder macOS saves screenshots to (⇧⌘5 › Options › Save to)
   with FSEvents. A file counts as a screenshot only if macOS tagged it with `kMDItemIsScreenCapture` and it still
   has the system name, so files you renamed yourself are never touched.
2. **Reads it on your Mac.** An on-demand XPC helper runs Vision OCR, then developer-aware rules extract
   file names (tabs, breadcrumbs, diff headers, stack traces), symbols, terminal commands and outcomes,
   error types, and GitHub PR/issue numbers.
3. **Names it.**
   - Code with a visible file and symbol gets `File.ext – symbol()` by rule; no AI is needed.
   - Errors, terminals and GitHub pages also follow rules.
   - Everything else is named by Apple's on-device language model (Foundation Models). The model only
     sees prose-framed OCR text, and every answer is checked against the text on screen.
   - Without Apple Intelligence, names come from rules and on-screen headings.
4. **Renames safely.** The rename is atomic and never overwrites anything; a name collision gets a ` (2)` suffix.
   A `com.shotnamer.processed` extended attribute marks handled files. Every rename can be undone from the menu.

**Lightweight by design.** The menu-bar app idles at about 17 MB with no polling or timers. Vision and the
language model run in a separate helper (`ShotNamerAnalyzer.xpc`) that launches on demand and exits about
30 seconds after its last job, returning its memory (around 220 MB while active). In Low Power Mode the
language model is skipped.

**Private.** Nothing leaves your Mac. Screenshot text is never stored or logged; history keeps only file names.

## Requirements

- macOS 26 (Tahoe) or later, on Apple silicon.
- Xcode Command Line Tools (`xcode-select --install`). Full Xcode is optional.
- Apple Intelligence turned on, for natural titles (optional).

## Build & run

```sh
make test      # unit tests (Swift Testing)
make eval      # render synthetic screenshots, check names against golden expectations
make run       # build, assemble and sign build/ShotNamer.app, then launch it
make install   # copy to /Applications and launch (do this before enabling Launch at login)
```

To dry-run the namer over your own screenshots without renaming anything:

```sh
swift build -c release --product shotnamer-eval
.build/release/shotnamer-eval ~/Desktop             # add --verbose to see the signals, --no-llm for rules only
```

To share the app, `make dmg` creates `dist/ShotNamer-<version>.dmg` with a `.sha256` checksum, ready for a GitHub
Release. `Distribution/` holds a public README and release notes for a releases-only repository. With a paid Developer
ID, `make notarize SIGN_ID="Developer ID Application: …"` signs, notarizes and staples the DMG, so users don't see the
Gatekeeper warning.

The app is ad-hoc signed (`SIGN_ID=-`). Because of that, macOS may ask for folder access again after each
rebuild. To avoid this, sign with a stable identity: `make install SIGN_ID="Apple Development: you@example.com"`.

## Permissions

| Permission | Why | Required |
|---|---|---|
| Desktop (or your screenshot folder) | read new screenshots and rename them | yes, asked on first launch |
| Accessibility | read the captured window's title, for example the editor's active file, when your selection doesn't include the tab bar | optional, off by default |

No Screen Recording permission is needed: the app only reads files macOS has already saved.

## Using it

- **Menu bar:** pause or resume, see recent renames, and for each one Show in Finder, Rename…, Undo, or Copy Path.
- **Settings:**
  - Launch at login
  - Rename automatically, or *suggest and confirm*
  - Screenshot folder override
  - Developer context (Accessibility)
  - Analysis details
- **Rename Existing Screenshots…:** scans the folder for screenshots that still have their system names, lets
  you review or edit the suggestions, then renames the ones you select.

## Project layout

```
Sources/
  ShotNamerCore/       pure logic (no Vision / ML): extractors, categorizer, naming planner, prompts,
                       validator, secret scrubber, filename formatter, renamer, xattrs, XPC protocol
  ShotNamerAnalysis/   Vision OCR + Foundation Models + Analyzer orchestration
  ShotNamerAnalyzer/   XPC service (idle exit)
  ShotNamer/           menu-bar app: watcher, window context, XPC client, history, UI
  shotnamer-eval/      CLI: dry runs, synthetic fixtures, golden checks
Tests/ShotNamerCoreTests/
Support/               Info.plists, icon generator
```

## Troubleshooting

- **Nothing happens.**
  - Check that the menu shows *Watching …*.
  - Check that System Settings › Privacy & Security › Files and Folders allows ShotNamer.
  - With the floating thumbnail on, macOS writes the file only after the thumbnail disappears (about 5 s).
- **A file wasn't renamed.** Turn on *Show analysis details* in Settings to see what was detected.
- **Re-process a file.** `xattr -d com.shotnamer.processed "<file>"`, then use *Rename Existing Screenshots…*.
- **Uninstall.** Quit ShotNamer, delete the app, then run
  `rm -rf ~/Library/Application\ Support/ShotNamer && defaults delete com.shotnamer.ShotNamer`.
