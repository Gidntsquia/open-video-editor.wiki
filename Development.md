# Development

## Cache

Thumbnails, waveforms, 960 px proxies (built automatically for HEVC, very large or high-bitrate footage) and export temp files live in `cache/` inside the app folder: the repo from source, the folder holding `Open Video Editor.exe` in the release zip. If that folder isn't writable (e.g. under Program Files) they go to `%LOCALAPPDATA%\Open Video Editor\cache`. `OVE_CACHE` overrides both. Code: `shared/paths.js`. It is capped at 2 GB and the **Clear cache** button empties it. Nothing is written elsewhere except your chosen export/project paths. Source media is never modified.

## Tests

`npm test` (export with every feature, plus the `ove` CLI: batch, bad input, round trip; needs `ffmpeg` on PATH or `FFMPEG_BIN`) and `node test/sync.test.js` (flash/beep A/V sync through cuts and 2x speed).

Mouse-driven scenarios: from WSL run `test/deploy.sh` (copies the repo to `D:\ove-test`), then `node.exe test/run.mjs core|edit|inspector|hevc|...` from `/mnt/d/ove-test`. They drive the app over CDP (port 9222). Set `OVE_INACTIVE=1` so the window doesn't take focus.

## Install notes

- Needs Node 22.12+ (the version Electron 44 declares) and Git. On Node 18, `npm.cmd start` fails because Electron 44's installer `require()`s an ES module (Vite 8 also declares 20.19+). Checked on 2026-10-11 with portable Node 18.20.8 (fails) and 22.12.0 (works) and nothing else on PATH but Git.
- Use `npm.cmd`, not `npm`. PowerShell's default execution policy blocks `npm.ps1`. Do not change the policy; `npm.cmd` avoids it.
- `npm start` builds the UI and opens the app. First run downloads Electron and a static ffmpeg build (about 250 MB inside `node_modules`). `scripts/start.js` runs their install scripts if npm skipped them.
- The app is a native Windows window (not WSLg). Do not launch it from WSL.

## Packaging and releases

- `npm.cmd run dist` (on Windows, from a clean checkout) installs dependencies if needed, builds the UI and runs electron-builder: `release/Open-Video-Editor-<version>-win-x64.zip` (about 190 MB, x64 only, not code-signed). `release/` is gitignored. Code: `scripts/dist.js`, the `build` field in `package.json`, `packaging/win/`.
- The zip holds `Open Video Editor.exe`, `ove.cmd`, `ove-mcp.cmd`, `register-ovep.cmd` / `unregister-ovep.cmd` (HKCU, no admin) and a `README.txt`. ffmpeg and ffprobe are unpacked next to `app.asar` so they can run.
- The app takes a `.ovep` path as its first argument and is single-instance: opening a second project hands it to the running window.
- Icons: `assets/icon.svg` (plus `icon-small.svg` / `icon-16.svg` for 16-32 px) are rendered to `icon.ico`, `icon.png` (512), `icon-1024.png` and `social-preview.png` by `npm.cmd run icons`.
- Release: build the zip, check it on a clean Windows user (`test/fresh.mjs` drives import, cut, export and Clear cache on the unzipped app), then `gh release create v<version> --draft` with the zip and publish from GitHub.
- README gifs are recorded from the real app over CDP with `test/gif/` (`rec.mjs` records screencast frames with a drawn cursor and captions; `encode*.sh` make the gif).

## Credits

Electron (MIT), React (MIT), zustand (MIT), Vite (MIT), ffmpeg-static (GPL-3.0 build of FFmpeg, https://ffmpeg.org), ffprobe-static (MIT, bundles FFmpeg's ffprobe). FFmpeg is licensed LGPL/GPL by its authors.
