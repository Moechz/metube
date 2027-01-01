# MeTube for TOS v2026.11.14-001

Fixes YouTube downloads failing with:

```
[youtube] No supported JavaScript runtime could be found. Only deno is enabled by default; to use another runtime add --js-runtimes RUNTIME[:PATH] ...
[youtube] This video is not available Only images are available for download. ...
ERROR: [youtube] <id>: No video formats found!
```

## Cause

The package shipped **yt-dlp 2026.08.19** (the version locked by MeTube
2026.08.28). Current YouTube player clients require a newer yt-dlp and its
n/sig challenge solver. The package bundled quickjs-ng, but the launcher
enabled it by runtime name only (`{"quickjs": {}}`), relying on `PATH`.

## Fix

- Upstream MeTube **2026.11.14**.
- Bundle **yt-dlp 2026.10.26** and **yt-dlp-ejs 0.8.0** (versions locked by
  upstream `uv.lock`). `yt-dlp-ejs` provides the n/sig solver; no
  `--remote-components` download is used.
- Keep **quickjs-ng(qjs)** at `/opt/metube/bin/qjs`. The launcher default is
  now `{"js_runtimes": {"quickjs": {"path": "/opt/metube/bin/qjs"}}}` — an
  explicit path, not `PATH` lookup. Users who set `js_runtimes` themselves are
  not overridden.
- `build.sh verify` asserts yt-dlp 2026.10.26, yt-dlp-ejs 0.8.0, the bundled
  solver scripts, qjs presence and the explicit runtime path.

## Assets

| Platform | File |
|---|---|
| x86_64 | `metubedownload_x86_64.deb` |
| aarch64 | `metubedownload_aarch64.deb` |

SHA-256 values are published as `.sha256` sidecars next to each asset and in
the release body. Source-built release artifacts are produced by the public
GitHub Actions workflow; compat builds are marked in `/opt/metube/BUILD-INFO`
and are not submitted.
