# AGENTS.md

MCP server that lets an AI draw pixel art in Aseprite. Python (FastMCP) exposes a three-tool surface backed by an op registry; each op is implemented in `.lua` and run inside Aseprite, either as a headless CLI subprocess or over a WebSocket bridge to a live Aseprite window.

## Commands

```bash
pip install -e ".[dev]"      # runtime deps + pytest
python server.py             # start MCP server over stdio
pytest                       # all tests; fast, no Aseprite needed
pytest -m "not e2e"          # skip tests that need real Aseprite
pytest -m e2e                # real Aseprite; auto-skips if not found
pytest tests/v2/test_apply_tool.py::test_apply_operations_happy_path -v

# on-machine harnesses (tests/live/, NOT collected by pytest - real Aseprite, real exit code)
python tests/live/probe_server_version.py      # is this build behaving as specified?
python tests/live/live_smoke.py --all          # 8 regression scenarios incl. big-canvas timing
python tests/live/ws_probe.py                  # websocket bridge: protocol, simulated ext, fallback
```

No linter, formatter, or typechecker is configured — do not invent one.

`tests/` is local-only: it is gitignored and never published to the repository. In a fresh clone these commands have nothing to run.

`ASEPRITE_PATH` overrides Aseprite auto-detection (`src/aseprite_locate.py`: env var → `PATH` → common install locations, see `src/config.py`). Set it to run e2e, the `tests/live/` harnesses, or the server for real.

## Architecture

```
server.py            create_server(): builds Config/runner/SessionManager, registers the v2
                     three-tool surface + resources + prompts; starts session cleanup thread
src/config.py        env vars -> Config; scripts_dir is fixed at <root>/scripts (not env-configurable);
                     work_dir defaults to <root>/work and is resolved to an absolute path
src/session.py       SessionManager: <work>/sessions/<uuid>/canvas.ase; expiry sweeps the
                     filesystem, not the in-memory registry
src/runner.py        AsepriteRunner (CLI subprocess) and WebSocketRunner (bridge); identical run_script()
src/bridge.py        WebSocket server in a background thread; tab-delimited text protocol
src/v2/registry.py   REGISTRY (OpRegistry): single source of truth — OpSpec = name / category /
                     Pydantic params / lua function / mutating+destructive flags; validate() + catalog()
src/v2/compile.py    ops[] -> one generated Lua program; prints one JSON line after __MCP_JSON__
src/v2/executor.py   Engine: per-session lock, CLI file backup, atomic apply, dry_run, undo/redo
src/v2/result.py     Envelope / OpResult / stable ErrorCode — returned by apply_operations and
                     run_lua; inspect instead returns a fastmcp ToolResult
src/v2/inspect.py    metrics computed from the scale-1 exported PNG (palette, bbox, coverage, ...)
src/v2/tools.py      register_v2_tools(): apply_operations, inspect, run_lua
src/v2/ops/          built-in op definitions: draw_ops.py, session_ops.py (imported by __init__.py)
scripts/mcp_common.lua  shared Lua helpers (sprite I/O, draw primitives, selection masks)
scripts/ops_*.lua    op implementations grouped by category, named _mcp_op_<name>
scripts/inspect.lua  read-only perception export (works on a temp copy; never modifies the document)
scripts/mcp_run_lua.lua / scripts/undo.lua / scripts/redo.lua  run_lua entry + ws-mode native history
extension/main.lua   Aseprite extension; connects as WebSocket client, dofiles scripts, captures print()
tests/v2/            pytest suite (local-only, gitignored; mocked runner, Lua is never executed)
tests/live/          on-machine harnesses (local-only, gitignored), run by hand against real Aseprite
```

- **Tool surface**: `apply_operations` (only mutation entry; batches run in one `app.transaction`), `inspect` (read-only preview + metrics), `run_lua` (escape hatch; requires `unsafe=true` + `confirmed=true`). Destructive ops (`clear_canvas`, `delete_layer`, `close_session`) require `confirmed=true`, and so does `paint_grid` whose grid file lives outside the work directory (it `dofile`s Lua, same power as `run_lua`).
- **Ops**: `create_sprite`, `open_sprite`, `save_sprite`, `close_session`, `add_layer`, `set_layer`, `delete_layer`, `set_palette`, `draw_pixel`, `draw_rect`, `draw_line`, `draw_ellipse`, `fill_region`, `clear_canvas`, `undo`, `redo`; structural ops `add_frames`, `set_durations`, `add_tag` and file-driven `paint_grid` live in `src/v2/ops/structure_ops.py` / `draw_ops.py`; non-mutating `export` (png/gif/sheet/frames) lives in `export_ops.py` and returns artifacts plus durations/tags/frame rects. `export`-only batches do not save the `.ase`, and every artifact path is verified after the run.
- **Indexed drawing**: draw ops resolve hex through the sprite palette; call `set_palette` first. Palette index 0 is transparent. `inspect.metrics.frame_diffs` holds one previous-frame diff when `frame>1`; use exported frames + `pixelqa.py` for full sequence QA.
- **`atomic=false` means partial success**: the ops that worked are saved and reported one by one, the failed op keeps its reason, and the envelope comes back `ok=true` with a `partial success: N of M ops...` warning. `atomic=true` (default) rolls the whole batch back and returns `ok=false` with `op_index`.
- **CLI mode (default, `ASEPRITE_MCP_MODE=cli`)**: one `aseprite -b` process per call. No UI. State persists only via the session `.ase` file.
- **Live mode (`ASEPRITE_MCP_MODE=ws`)**: operates `app.activeSprite` in the running Aseprite. Save is a no-op; callbacks can lag when the window is unfocused. Headless `aseprite -b` has **no undo history at all** (`app.command.Undo()` is a silent no-op), so `undo.lua`/`redo.lua` only ever do anything in a live Aseprite.

## Critical gotchas

- **`--script-param` MUST precede `--script`**, or `app.params` is empty. Order is enforced in `AsepriteRunner.run_script`; still applies to the legacy scripts and `mcp_run_lua.lua`.
- Scripts read `app.params["key"]`; all values are strings. Aseprite Lua has **no `loadstring`**, so params are passed as `key=value` — v2 instead compiles op params to Lua literals (`src/v2/compile.py`).
- **`json.decode` returns a userdata, not a table** — `pairs()`, `#` and field access do not work on it. Data files handed to Lua ops must be Lua table files loaded with `dofile` (see `paint_grid`).
- Every script's first lines must conditionally load `mcp_common.lua` only if `not _G._mcp_common_loaded` (Live mode preloads it, CLI mode does not).
- Use `_mcp_get_sprite(file)`, `_mcp_get_target_image(sprite, layer, frame)`, then `_mcp_maybe_save(sprite, file)`. `layer`/`frame` are **1-based**; missing cels are auto-created, but **layers and frames are not** — a fresh sprite has one layer and one frame, so `frame=2` needs `add_frames` first (`layer=2` still needs `run_lua`).
- **Out-of-canvas coordinates must be rejected in Lua, not left to Aseprite.** `image:drawPixel()` outside the cel is a silent no-op, so `draw_pixel`/`draw_rect`/`fill_region` bounds-check against `image.width`/`image.height` before drawing (as `paint_grid` always did). Give any new coordinate-taking op the same check; otherwise the batch reports `ok` and the pixel is simply gone.
- `apply_operations` validates every op and enforces the confirmation gate **before** creating a session; with no `session_id`, a first `create_sprite`/`open_sprite` auto-creates the session and injects `file`.
- `AsepriteRunner` forces `encoding="utf-8"` and a timeout of `Config.script_timeout` seconds (`ASEPRITE_TIMEOUT`, default 30 — Windows GBK would otherwise corrupt JSON output, and big-canvas work needs a bigger budget).
- **`app.transaction` only works once a document is open**, so the atomic batch runs the opening op (or `_resolve()`) *first*, then probes the transaction, then runs the rest inside it. Moving the probe back to the top makes every batch warn about a transaction that can never engage.
- v2 batch output is one JSON line after the `__MCP_JSON__` marker, parsed by `parse_result_stdout` (`src/v2/compile.py`); `inspect.lua` prints its metadata JSON on the last stdout line.
- **`Sprite:saveCopyAs("x.png")` on a multi-frame document writes `x1.png … xN.png` and never `x.png`.** `inspect.lua` collapses its temp copy to a single frame (`deleteFrame`) before exporting, which is what keeps the agreed filenames intact; the tool's `frame` param picks the frame.
- `run_lua` goes through `Engine.run_lua`: it writes the snippet to `<work>/sessions/<id>/_run_lua.lua` and runs it under the same per-session lock (`Engine.session_lock`) **and the same file snapshot** as `apply_operations` — a failing snippet rolls the `.ase` back, a successful one promotes it to `undo_backup.ase`.
- CLI undo/redo are single-step file swaps (`<work>/sessions/<uuid>/undo_backup.ase` / `redo_backup.ase`); Live mode uses Aseprite's native history.
- **`<work>` is the server's state directory — nothing else belongs there.** Sessions live in `<work>/sessions/<uuid>/` (only UUID-named dirs are ever swept, so a stray file is never mistaken for a session) and the stripped-`APPDATA` stand-in lives in `<work>/.appdata`. Agents drawing sprites should keep their own generator files wherever they like and hand them over by absolute path (`paint_grid`, `run_lua`'s `dofile`).
- **Results are pruned, never echoed.** `op_results` carries only what the server learned at runtime (`_novelty` in `src/v2/executor.py` drops any field equal to the caller's own params, and drops the whole entry when nothing remains); `dry_run` returns just the verdict unless `verbose=true`; the two mutation tools pass `output_schema=None` so no schema rides along in every tool list. Don't reintroduce per-op echo — it cost ~61 bytes per op.

## Adding an op

1. Implement `_mcp_op_<name>` in `scripts/ops_<category>.lua` (use the standard conditional `mcp_common.lua` header; reuse `_mcp_pixel`/`_mcp_rect`/`_mcp_fill`/`_mcp_blur`/selection-mask helpers).
2. Define its Pydantic params in `src/v2/ops/<category>_ops.py` and register it with `REGISTRY.register(OpSpec(..., lua="_mcp_op_<name>", mutating=..., destructive=...))`; a new category module must also be imported in `src/v2/ops/__init__.py`.
3. Add tests under `tests/v2/` — registry/compile-level plus tool-level with a mocked runner (see `tests/v2/test_apply_tool.py` for the fixture pattern). Lua is not executed in tests.

## References

- `README.md` / `README_CN.md` — install, client config, Live-mode setup, 3-tool surface, demo.
- `CLAUDE.md` — deeper architecture notes; its tool counts are outdated, trust the code.
- `docs/` — pixel-art workflow/standards doc (Chinese). Local only: the whole directory is gitignored and never published.
