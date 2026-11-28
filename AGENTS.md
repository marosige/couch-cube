# Couch Cube – agent rules

Native macOS (AppKit, Apple Silicon, macOS 13+) app that turns a Mac into a couch gaming console.
These rules apply to every AI coding agent working in this repository (`CLAUDE.md` points here).

## Working agreement

- **Autonomy:** make technical decisions yourself, including versioning. Ask only when a requirement is
  ambiguous or an action is destructive or hard to undo.
- **Communication:** short and result-first: what changed, what was verified, what is still open.
  Answer in the language the owner writes in.
- **Branches:** one branch per version, named `claude/<version>` (e.g. `claude/0.1.0-alpha.16`). After each
  release, start the next version's branch. Commit and push there; CI runs on every push.
- **No pull requests.** This is a one-person project: the owner reviews the result on the branch and merges
  it into `main` only when they say so. Merging a version change into `main` publishes a release.
- **Commits:** Conventional Commits, `type(scope): imperative summary`, at most 72 characters. Types:
  `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`; `!` marks a breaking change.
  Keep commits small and focused; explain the *why* in the body when it is not obvious.
- **Scope:** change only what the request needs. Do not refactor code outside the request. If something
  else is worth improving, suggest it and ask; touch it only with the owner's permission.
- **Bugs:** first write a test that reproduces the bug, then fix it. For UI-only fixes say how you verified it.
- **UI work:** read `DESIGN.md` first and update it with the change.
- **Never:** force-push `main` or rewrite published history, create tags or edit releases by hand (CI does it),
  commit secrets or build output (no tokens, keys or personal data in the repo, logs or screenshots), or add third-party Python packages (the code and tests use the standard
  library only).

## Layout

- `setup/CouchCube/*.swift` – the app (`ConsoleSetup` binary). `SetupController.swift` holds all
  stored state, inits and overrides; behavior lives in `SetupController+<Area>.swift` extensions.
  Stored properties cannot live in extensions, so new state goes into `SetupController.swift`.
  Top-level models/views have their own files (`Models.swift`, `Controllers.swift`, `ShopModels.swift`…).
  `main.swift` is the entry point. Keep files to one area; split rather than grow past ~1,500 lines
  (`SetupController+SmokeTests.swift` is the known exception).
- `setup/ConsoleAutoLaunch.swift`, `setup/GenerateIcon.swift` – separate small binaries.
- `scripts/console.py` – backend CLI the app calls (JSON on stdout); helper modules beside it
  (`shop.py`, `deals.py`, `wishlist.py`, `rates.py`, `store_accounts.py`, `windows_downloads.py`, `releases.py`).
  Runs on the bundled Python 3.13 and must also run on macOS's `/usr/bin/python3` (3.9).
- `tests/` – `unittest` suite (no third-party packages). Some tests read Swift sources statically.
- `README.md` – user-facing. `DESIGN.md` – page-by-page UI/behavior spec; keep it in sync with UI changes.
  `ROADMAP.md` – the owner's goal and milestones; read it before planning features.
- UI review without a Mac: the **Screenshots** workflow (runs on pushes to `claude/**`) pushes a PNG of
  every page in light and dark mode to the `ci-screenshots` branch; `git fetch origin ci-screenshots` and look.
- `docs/` – GitHub Pages website (couchcube.marosi.me), served from `main:/docs`.

## Checks (definition of done)

```sh
python3 -m unittest discover -s tests          # always, before every push
for s in scripts/*.sh; do bash -n "$s"; done
```

Swift only builds on macOS (`bash scripts/build-setup-app.sh`). Without a local Swift compiler,
push and wait for a green **Checks** workflow (`native-app` job on macos-15 with Xcode 26, see
`scripts/select-xcode.sh`; an older SDK loses the Liquid Glass look). The full DMG smoke test runs in the
**Release** workflow; start it by hand (workflow_dispatch) to verify without publishing.

A change is done when it has tests where practical, `DESIGN.md` matches any UI change, `README.md` matches any
user-visible change, and Checks are green.

## Versions and releases (agents manage these)

- SemVer, single source `config/release.json` (`version`, integer `build`). Change it only with
  `python3 scripts/version.py bump <alpha|beta|rc|patch|minor|major|release>`; never edit version
  strings elsewhere (build scripts, workflows and verify-release read it).
- Info.plist: `CFBundleShortVersionString` = numeric core, `CFBundleVersion` = build,
  `CouchCubeVersion` = full SemVer (used by the update check).
- A version change merged to `main` triggers `.github/workflows/release.yml`: build, verify, then it
  creates tag `v<version>` and the GitHub release itself (pre-release for -alpha/-beta/-rc).
  Releases are created by CI only; never plan on tagging or editing them by hand.
- Current phase: `0.1.0-alpha.N` (untested on real hardware for SSD erase, login auto-launch and
  controller hotplug). Bump `alpha` for each test build the owner should try; move to `beta` once
  those flows are confirmed on a real Mac; `release` for 0.1.0.

## Identifiers

- Bundle ID `me.marosi.couchcube`; settings in `~/Library/Application Support/Couch Cube`.
- Pre-rename names are migrated, not used: `org.macgameconsole.setup` (UserDefaults copied once in
  `main.swift`), `Application Support/Mac Game Console` (`migrate_app_support()` in console.py).
- Intentionally kept as on-disk formats: the library marker `.mac-game-console.json` (on users' SSDs)
  and the LaunchAgent label `com.mac-game-console.steam-big-picture`. Renaming either needs a migration.

## Principles already in the code

- Never erase, delete or overwrite without explicit, typed confirmation; re-validate plans by token.
- Network: only allow-listed HTTPS hosts, size limits, no credentials, no in-app browser. The one WebKit
  exception is Cube TV's web apps (`CubeTVWebApps.swift`): no address bar, main-frame navigation only to the app's own domain.
- No games, BIOS, firmware or keys are ever downloaded or bundled.
