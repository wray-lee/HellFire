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

## Build gotchas (found building 161.0.1)

- Linux `--enable-lto=full,cross` needs rustc's LLVM to equal the LLVM of Mozilla's bootstrapped clang (`~/.mozbuild/clang`). A newer system Rust fails at link with `ld.lld: Not an int attribute`. For 161: clang 22.1.8, so use Rust 1.95 to 1.98.x (1.98.1 reports LLVM 22.1.8). Rust 1.99+ is LLVM 23.
- Linux mozconfig must not carry `--as-milestone=release`: it only works on nightly.
- PGO training hard-codes ports 8888 and 8000 (`build/pgo/profileserver.py`, `build/pgo/index.html`). If something already listens on 8000 (WSL mirrored networking shares host ports), training dies with `Address already in use`; move the SP3 port in both files.
- If a PGO build is interrupted after a Rust toolchain change, delete everything in `objdir-opt` except `instrumented/`, or the final link fails with `ProfileSummary: IDs have conflicting values`.
- Both mozconfigs use `-j$(nproc)`. Measured on a 20-thread, 15.7GB Windows box, `-j10` already drove available RAM to ~0 (commit peaked at 34.6GB of a 37.8GB limit), so `nproc` threads there will page heavily. Budget about 1.5GB of RAM per job and lower `-j` by editing a copy of the mozconfig, not the repo's.
- Windows mozconfig needs `--enable-bootstrap` so configure fetches NSIS (`makensisu`). Do not rely on a hand-set `MAKENSISU` path.

## Rules

- Do not patch Firefox source for Windows. Changes go in the mozconfig.
- Keep PGO, full LTO, `--enable-release`, and the privacy flags (`--disable-crashreporter`, `--disable-updater`, telemetry off) unless diagnosing a compiler failure.
- Commit as `wray-lee <i@wray7.top>`.
- Working clones and logs go under `tmp/` (git-ignored) and get deleted when the task ends.
