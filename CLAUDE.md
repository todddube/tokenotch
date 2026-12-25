# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Tokenotch is a macOS 14+ menu bar app (AppKit + SwiftUI) that shows Claude usage limits. This is a fork: `origin` is `todddube/tokenotch`, `upstream` is `ChathurangaBW/tokenotch`. Changes go upstream through PRs. This file exists only on the fork's `main`, so start PR branches from `upstream/main`, not `main`, or it ends up in the PR. To sync, merge `upstream/main` into `main`.

## Build, test, run

There is no SwiftPM package, and the real build does not use Xcode: `build.sh` and `test.sh` call `swiftc` directly. SourceKit shows false "cannot find type" errors across files for that reason, so trust the compiler, not the editor diagnostics.

- `./test.sh` builds and runs all tests. There is no way to run a single test: `Tests/main.swift` is a hand-rolled runner (`check` / `expect`) that calls each suite (`accountTests()`, `liveTests()`, `activityTests()`, ...). Comment out the other calls in its last `MainActor.assumeIsolated` line to run one suite.
- `./test.sh` compiles only `Usage, Layout, CLI, Accounts, Live, Activity, SingleInstance, OpenMenus, Pace, Season` from `Sources/` plus `Tests/*.swift`. A new source file the tests need must be added to the list in `test.sh`. It also typechecks `Sources/` in Swift 6 mode against the macOS 15 SDK if one is installed, and fails if the Xcode project's version or file list doesn't match.
- CI also runs `swiftc -typecheck -swift-version 6 -target arm64-apple-macosx14.0 Sources/*.swift`. `Sources/` must stay clean in Swift 6 mode while the build itself uses Swift 5. `Tests/` does not compile in Swift 6 (known).
- `./build.sh --zip` builds the universal app into `build/Tokenotch.app` and zips it, without installing. Plain `./build.sh` installs to `~/Applications`. To install to `/Applications`, quit the running copy by pid, then `ditto build/Tokenotch.app /Applications/Tokenotch.app` and `open` it.
- `Tokenotch.xcodeproj` is generated from `project.yml` (`xcodegen`; rerun after adding or removing a source file). It has an app scheme and a `Tests` scheme (a command line tool running the same suites as `test.sh`). It is for working in Xcode; releases come from `build.sh`, but CI also builds both schemes, so keep it working. `MARKETING_VERSION` and `CURRENT_PROJECT_VERSION` in `project.yml` must be bumped together with `build.sh`.
- Version is hardcoded in the Info.plist heredoc in `build.sh` (`CFBundleShortVersionString`, `CFBundleVersion`); bump both there. `About.swift` reads them at runtime.
- Don't `pkill -x Tokenotch`: it also kills copies you started for testing. Stop only the pids you started.

## Architecture

- `main.swift` is the entry point for two modes: the app itself, or the status line command that Live sync installs into Claude Code's `settings.json`.
- Usage data is not fetched over the network. `CLI.swift` finds the `claude` binary (a login-shell search, coalesced and throttled) and runs `claude -p "/usage"`. `Usage.swift` then reads `cachedUsageUtilization` from `~/.claude.json` (or an added account's own config folder). That file is internal to Claude Code and may change. The "monthly" bar is an estimate built from weekly numbers (`MonthTracker`).
- `Accounts.swift` (`AccountManager`) owns the account list, sign-in and the refresh schedule. `UsageStore` is one account's numbers.
- `Live.swift` implements Live sync: it splices only the `statusLine` member of `~/.claude/settings.json` with a byte-level scanner (`JSONSpan`) so the user's file isn't reformatted, keeps a backup, and restores it on turn-off. Any change here must preserve that "touch only our member" property; it is the fix for upstream issue #1 and has dedicated tests.
- `AppDelegate.swift` owns the status item and the `NotchPanel` dropdown. The menu bar image is drawn by `draw()` into a 2x bitmap (set `rep.size` before creating the graphics context). It redraws only when its inputs change, because redraws are the main idle CPU cost.
- `Panel.swift` is the SwiftUI dropdown. `PanelState` is shared between it and the delegate. The blur is forced dark, so the dropdown looks the same in light and dark mode; only the menu bar item follows the system appearance. `Layout.swift` holds the window size and placement, and tests check it across many screen sizes, so changing the window height means re-running them.
- Activity: `Activity.swift` samples CPU time with libproc (process names, paths and CPU times only, own user's processes only). It counts Claude Code (process `claude`, or a path containing `/claude/versions/`) and the Claude app (path containing `/Claude.app/`). `ActivityMonitor` samples once a second only while the dropdown is open or the menu bar shows the activity line, otherwise only scans for sessions once a minute, and publishes to SwiftUI only while the dropdown is open. Keep it that way; the CPU budget is about 0% closed and about 0.5% with the menu bar line.
- The second menu bar meter choice is `UserDefaults` key `secondBar` (`"session"` default, or `"month"`). `AppDelegate` observes defaults changes to redraw and to start or stop activity sampling.
- `SingleInstance.swift` makes the newest version win when several copies run. An app replaced on disk under a running copy counts as stale. Replacing an installed app by hand while it is running is why this exists.

## Development flags and screenshots

`DevTools.swift` documents `--open`, `--pin-open` (don't close on outside click), `--fake-activity`, `--demo-config <file>` and `--snapshot <folder>`. The app reads `FileManager.homeDirectoryForCurrentUser`, which ignores the `HOME` environment variable, so for screenshots use `--demo-config` with a made-up account and a copy of the app with a different bundle ID. Never commit or publish an image showing a real name or email.

## Conventions

- The project uses no file headers; doc comments are `///` and kept accurate.
- Run the `swift-code-reviewer` subagent on changed Swift before committing (also in the user's global instructions). `.claude/swift-standards.md` is its working file and is deliberately left untracked.
- Commits end with `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`.
