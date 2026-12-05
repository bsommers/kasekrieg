# Vendored: gantt-swarm-tracker

These files are a vendored copy of [gantt-swarm-tracker](https://github.com/bsommers/gantt-swarm-tracker)
at commit `d917f2aa34373c1d74b1219d4ec08b06899551a5` (2026-11-24), MIT licensed (see `LICENSE`).
It replaces the stock swarm-tracker dashboard with the Gantt timeline, Sound Studio and progress recorder.

| file | origin |
|---|---|
| `bin/serve.mjs` | gantt-swarm-tracker, unchanged |
| `bin/recorder.mjs` | gantt-swarm-tracker, unchanged |
| `bin/track.mjs` | gantt-swarm-tracker, unchanged |
| `dashboard/index.html` | gantt-swarm-tracker, unchanged |
| `dashboard/sound-studio.js` | gantt-swarm-tracker, unchanged |
| `LICENSE` | gantt-swarm-tracker, unchanged |
| `PROTOCOL.md` | gantt-swarm-tracker, unchanged |
| `server.mjs` | local shim: runs `bin/serve.mjs` with the old env defaults |

Unchanged entry points: `tools/tracker/server.mjs` (same `TRACKER_ROOT` / `TRACKER_PORT` / `TRACKER_HOST` env as
before, default root still the repo root, plus optional `TRACKER_CODE_DIRS` and `TRACKER_ALLOW`) and `tools/track.mjs`
(this repo's reporter, untouched). `bin/track.mjs` is the vendored reporter: it accepts the same
`<id> <state> [pct] "<msg>"` and `--check` forms and adds `--root`, `--init` and `--phase`.
The old `tools/tracker/index.html` is replaced by `dashboard/index.html`.

Nothing from the old dashboard's API is dropped; `/files/` still serves only `out/` and `dist/`.

To update: copy `bin/serve.mjs`, `bin/recorder.mjs`, `bin/track.mjs`, `dashboard/index.html`,
`dashboard/sound-studio.js`, `LICENSE` and `PROTOCOL.md` from a newer gantt-swarm-tracker checkout and update the commit above.
Do not edit the vendored files here; change them upstream.
