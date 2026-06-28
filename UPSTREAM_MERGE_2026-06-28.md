# Upstream merge notes — 2026-06-28

Merged `upstream/beta` (wolfmanstout/talon-gaze-ocr) into the local `trillium` branch.

- **From:** `40f2d51 Merge branch 'main' into beta` (prior merge base on `trillium`)
- **To:** `83176fc Merge branch 'main' into beta` (upstream/beta tip)
- **Merge commit:** `e00492e` on `trillium`
- **Result:** auto-merged cleanly, no conflicts. Only `gaze_ocr_talon.py` required a non-trivial three-way merge.

## Diffstat

```
25 files changed, 1931 insertions(+), 523 deletions(-)
```

Largest changes by file:

| File | Lines |
|---|---|
| `gaze_ocr_talon.py` | +538 / heavy refactor |
| `uv.lock` | +534 / dependency churn |
| `scroll_probe_cache.py` *(new)* | +285 |
| `.tests/test_scroll_probe_cache.py` *(new)* | +538 |
| `.tests/test_scroll_detection.py` | +167 |
| `.subtrees/screen-ocr/tests/talon_backend_test.py` *(new)* | +142 |
| `scroll_detection.py` | +83 |
| `gaze_ocr_unprefixed_scroll.talon` *(new)* | +28 |
| `.subtrees/screen-ocr/screen_ocr/_talon.py` | +34 |
| `timestamped_captures.py` | +17 |
| `pyproject.toml` | +14 |
| `settings_beta_mac.talon` *(new)* | +5 |
| `gaze_ocr.talon` | +4 |
| `emacs_settings.talon → settings_emacs.talon` | rename |

## What's new (functional)

### Scrolling — enhanced probe cache
- New `scroll_probe_cache.py` module + `test_scroll_probe_cache.py` (538-line test suite).
- Cached probe skipping for enhanced scrolling (`48cf023`) avoids re-probing identical scroll states.
- `scroll_detection.py` reworked to plug into the new cache.

### Gaze window lookup
- `e1a8dab` — Prefer the **active window** when resolving the gaze target window. Previously could resolve to a stale background window if eye gaze drifted; now the active window wins.

### OCR overlay
- `9549030` — Fix OCR overlay "last commands" behavior.
- `ae94d07` + `b6d9392` + `39140da` — Optional Talon dark-background OCR inversion (added, then setting moved to its current home).

### Selection
- `457ab73` — Handle non-breaking space (` `, nbsp) when selecting adjacent whitespace. Previously nbsp could break adjacent-space selection silently.

### Beta-only additions
- `fee3a4c` — Enable beta mac OCR scroll settings (`settings_beta_mac.talon`, new).
- `309dd89` — Add beta unprefixed gaze scroll aliases (`gaze_ocr_unprefixed_scroll.talon`, new).

### Captures
- `90a022a` — Handle missing Talon capture timestamps (`timestamped_captures.py`).

### File rename
- `6329db9` — `emacs_settings.talon` → `settings_emacs.talon`. No content change; if you reference the old name anywhere outside the merged tree, update the path.

## Subtree updates

Vendored upstream libraries advanced in lockstep:
- `.subtrees/gaze-ocr/gaze_ocr/_gaze_ocr.py` (small change)
- `.subtrees/screen-ocr/screen_ocr/_screen_ocr.py`, `_talon.py`, `screen_ocr_tool.py`
- New: `.subtrees/screen-ocr/tests/talon_backend_test.py` (142-line test suite)

## Tooling / CI / dependencies

- `f99cb62` / `69d1750` / `ff814d3` — Switch from `pre-commit` to `prek`.
- `4434773` + `cc853c7` — Switch type-checking hook to `basedpyright`, exclude local cache dirs from pyright.
- `68f5a28` — `pre-commit.ci` autoupdate moved to monthly.
- `0ebc0d0` — GitHub workflow follows uv best practices.
- `dd36e97` — dependabot now monthly with 7-day cooldown.
- `730f4e5` / `5c67368` — python-dependencies group bumps.
- `cc82ae8` — `actions/checkout` 6 → 6.0.2.
- `424e452` — numpy 2.4.2 → 2.4.3.
- `e59c894` — line-profiler 5.0.1 → 5.0.2.
- `87a3e25` / `ab966a8` / `7dc1556` / `d300fab` / `867f9e2` / `dcd5f5a` / `7433b8f` — pre-commit.ci autoupdates.

## Repo plumbing

- `89e3058` — New `.agents/skills` symlink → `.claude/skills`.
- `.claude/skills/commit-main/SKILL.md`, `.github/dependabot.yml`, `.github/workflows/{push_subtrees,test}.yml`, `.pre-commit-config.yaml`, `AGENTS.md`, `README.md`, `pyproject.toml`, `uv.lock` all touched as part of the tooling churn above.

## Local commits preserved

The following local `trillium` commits remain ahead of upstream/beta and were carried through the merge unchanged:

- `ed0da18` feat: add white text borders to OCR overlay and disambiguation UI
- `7d0667f` fix: add dizzy as alias for @ in punctuation words
- `d6fac58` update choose to allow choosing as option as well
- `e064daa` change colors to red/green

## Followups to verify in-app

- Reload Talon and confirm overlay borders + colors (local commits) still render correctly alongside the new dark-bg inversion setting.
- Try gaze scroll with the new probe cache active — watch for any "scroll didn't fire" regressions on the first invocation of a session (cold cache).
- If you have any user config that referenced `emacs_settings.talon` by path, update to `settings_emacs.talon`.
