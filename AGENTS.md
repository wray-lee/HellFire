# HellFire fork: agent notes

Fork of the archived [CYFARE/HellFire](https://github.com/CYFARE/HellFire), maintained by wray-lee. Source-unmodified Firefox builds, tuned only through mozconfig and compiler flags. Windows code merged from [shanoor/HellFire-Windows](https://github.com/shanoor/HellFire-Windows).

## Layout

- `MozConfigs/Win64/mozconfig`: Windows build (clang-cl, PGO, full LTO, x86-64-v3).
- `MozConfigs/Linux64/mozconfig`, `hellfire_patcher.sh`, `linux_installer.py`: Linux side, inherited from upstream and not rebuilt by this fork yet.
- `taskfile.yaml`: local Windows pipeline (`setup`, `bootstrap`, `build`, `package`, `release`).
- `scripts/release.ps1`: creates the GitHub release with `gh`.
- `.github/workflows/check-version.yaml`: fails daily while the Firefox `release` branch version has no matching release here. It does not build.
- `release/`: staging for packaged artifacts, git-ignored.

## Release flow

Channel is Firefox stable (`release` branch of mozilla-firefox/firefox). Tag format is `<version>-stable`, for example `161.0.1-stable`.

Windows builds run on the maintainer's machine because GitHub-hosted runners cannot finish a PGO+LTO build. Needs MozillaBuild at `C:/mozilla-build`, rustup, sccache, Task, `gh` logged in.

```powershell
task setup; task bootstrap; task build; task package; task release
```

## Rules

- Do not patch Firefox source for Windows. Changes go in the mozconfig.
- Keep PGO, full LTO, `--enable-release`, and the privacy flags (`--disable-crashreporter`, `--disable-updater`, telemetry off) unless diagnosing a compiler failure.
- Commit as `wray-lee <i@wray7.top>`.
- Working clones and logs go under `tmp/` (git-ignored) and get deleted when the task ends.
