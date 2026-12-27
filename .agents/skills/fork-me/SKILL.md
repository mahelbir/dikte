---
name: fork-me
description: Maintain the personal Dikte fork. Use when adding a feature, taking an upstream release, testing or installing a local macOS build, or preparing a PR for yusufipk/dikte.
allowed-tools: Skill
---

# Dikte fork

Work on `fork-me` above a published Dikte release. Keep one commit per
feature and keep this skill in its own commit. Every upstream line changed
can conflict on the next release. Keep the fork's default branch aligned
with upstream. Check the current stack with:

```sh
git remote -v
git worktree list
base=$(git describe --tags --abbrev=0 --match 'v[0-9]*' fork-me)
git log --oneline --reverse "$base"..fork-me
```

## Permissions

The fork is public. The user permits normal pushes of finished work on
`fork-me` to `origin/fork-me` only. Verify the fork and the outgoing diff.
Ask before replacing remote history or cleaning up branches, worktrees or
builds. Each PR branch push, PR, comment or upload needs its own approval.

## Develop and test

Use a clean checkout and a uv environment. Reuse an existing compatible
environment. Run its Python directly so generated macOS launchers can find
PyQt6 in subprocesses. A temporary `uv run --with PyQt6` overlay failed here.

```sh
uv venv --python 3.12
uv pip install PyQt6 pyinstaller
.venv/bin/python -m unittest tests.test_hotkey tests.test_app_start
.venv/bin/python -S -m unittest tests.test_android_prompts
.venv/bin/python -m unittest discover
```

Choose focused tests for the edit. Run the full suite before sending.
The Android workflow reads desktop prompts without third-party packages.
Keep `config` importable without Qt, including when adding shortcut settings.

## Take a release

Fetch upstream tags and confirm the published release with GitHub.
Use a Dikte tag like `v2.6.0`, excluding bundled model and runtime tags.
Start from a clean `fork-me` and set `release` to the chosen tag.

```sh
git fetch --tags upstream
previous=$(git rev-parse fork-me)
base=$(git describe --tags --abbrev=0 --match 'v[0-9]*' "$previous")
git rebase --onto "$release" "$base" fork-me
git range-diff "$base..$previous" "$release..fork-me"
```

Resolve conflicts against the new code. Skip a feature only after verifying
the release covers it. Account for each old commit, including the skill,
then test and build. Leave open PR branches untouched.

## Build and install on macOS

For a local replacement, reuse the installed icon and bundled ffmpeg only
when their inputs match the release. Otherwise follow `packaging/build-dmg.sh`
in a fresh checkout. It clears `build/` and `dist/`.

```sh
app=/Applications/Dikte.app
bundle=$(plutil -extract CFBundleIdentifier raw "$app/Contents/Info.plist")
stage=$(mktemp -d)
DIKTE_ICNS="$app/Contents/Resources/Dikte.icns" .venv/bin/python -m PyInstaller packaging/dikte.spec --distpath "$stage/dist" --workpath "$stage/work"
candidate="$stage/dist/Dikte.app"
cp -a "$app/Contents/Resources/bin" "$candidate/Contents/Resources/"
codesign --force --deep --sign - --identifier "$bundle" "$candidate"
codesign --verify --deep --strict "$candidate"
"$candidate/Contents/MacOS/Dikte" --version
```

Install only when requested. Preserve update settings, history and config.
Check `dikte status --json` and wait for dictation, assistant and meeting
to be idle. Quit with `dikte quit` and wait for the original PID to exit.
Keep the old bundle temporarily while swapping in the verified app.
On failure restore it to the original path. Once verified, follow the user's
backup preference. The user currently wants no retained app backup.

Reopen the installed app. Verify the running process, version and
`dikte shortcut status --json`. A changed local signature can leave Fn
configured but unregistered. Even if Input Monitoring looks enabled,
removing Dikte from that list and adding the installed app again worked
on this Mac. The user grants access. Automatic paste uses Accessibility
separately.

For shortcut changes, distinguish simulated events from a keyboard test.
Check Fn alone, repeated taps, Fn with brightness and volume in both orders,
and a second shortcut. A short push-to-talk tap must leave the mic closed.
Check that shortcuts survive a restart.

## Send a change upstream

Follow `contribute-me`. Base each PR on current upstream or the approved
preceding PR head. Bring over just the relevant feature commits. Keep
this skill and its discovery link out of the PR. Verify the incremental
comparison for dependent PRs and test each submitted head independently.

## Lessons

Record a recurring project-specific correction here and keep one line in
the local project notes for comparison across forks. Replace stale guidance
when the project changes.
