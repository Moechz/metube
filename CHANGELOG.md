# Changelog

## 2026.11.14-001

Upstream refresh to MeTube 2026.11.14, fixing YouTube extraction failures.

- **Upstream upgraded** from 2026.08.28 to **2026.11.14**.
- **yt-dlp 2026.10.26** (was 2026.08.19) and **yt-dlp-ejs 0.8.0** are now the
  versions locked by upstream `uv.lock`. Newer yt-dlp is required for current
  YouTube player clients; the failure showed
  `No supported JavaScript runtime could be found` and
  `No video formats found`.
- **quickjs-ng(qjs) stays bundled** at `/opt/metube/bin/qjs`. The launcher now
  injects `{"js_runtimes": {"quickjs": {"path": "/opt/metube/bin/qjs"}}}` into
  `YTDL_OPTIONS` by default, so it uses an explicit path instead of relying on
  `PATH`. A user-supplied `js_runtimes` value still wins.
- **yt-dlp-ejs supplies the n/sig solver** from the installed Python package;
  `--remote-components`/runtime downloads are not enabled. Dependency updates
  ship with new deb releases.
- **Build verify asserts** yt-dlp 2026.10.26, yt-dlp-ejs 0.8.0, the solver
  scripts, the qjs binary and the explicit qjs path, so dependency rollback
  fails the build.
- Carries the **2026.08.28-019** nginx `^~` location fix and the earlier
  quickjs runtime, loopback-listener and architecture-aware `config.ini` fixes.

## 2026.08.28-019

- nginx: prefix the application `location` with `^~` so TOS access-control
  regex locations no longer steal the reverse-proxy path.

## 2026.08.28-018

- `config.ini` `platform` now follows the package architecture
  (`x86_64` / `aarch64`); the verify stage asserts it.
