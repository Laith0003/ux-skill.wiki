# Migration: v2 → v3

ux-skill v3.0 introduces a 7-axis synthesizer and a closed feedback loop. The Python public API got new modules but **all v2 APIs still work**. The CLI got 3 new commands but **all v2 commands still work**. The MCP server gained 3 new tools but **all 15 v2 tools still work**.

**Migration effort: ~0 for most users.** The new capabilities are additive.

## What's NEW in v3 (you can opt into)

### Python imports

```python
# v2 — still works
from engine import save_master, save_page, load_master, list_pages

# v3 — new
from engine import synthesize, compute_axes, synthesize_layout
from engine import compute_type_scale, evaluate, evolve, THRESHOLD
```

### CLI commands

```bash
# v2 — still works
uxskill init
uxskill lint <paths>
uxskill recommend
uxskill discover
uxskill generate
uxskill stats

# v3 — new
uxskill synthesize --industry fintech-payments --tone bold
uxskill evolve <html_path> [--force]
uxskill stats --decisions   # decisions log aggregate
uxskill stats --html         # write .ux/stats.html dashboard
uxskill lint --score-only    # just the int (for shell pipes)
uxskill lint --no-log        # skip decisions ledger write
```

### MCP tools

```
v2 (15):
  ux_recommend, ux_lint, ux_styles, ux_palettes, ux_type_pairs,
  ux_components, ux_industries, ux_motion_presets, ux_anti_patterns,
  ux_brands, ux_landing_patterns, ux_persist_save, ux_persist_load,
  ux_stats, ux_image_extract

v3 (3 added → 18 total):
  ux_synthesize
  ux_decisions_query
  ux_decisions_stats
```

## What CHANGED in v3 (small breaking changes)

### `lint()` return shape

The `LintReport` dataclass added a `score: int` field (0-100, severity-weighted).

```python
# v2
report = lint(["src/"])
report.findings           # works
report.exit_code          # works
report.counts()           # works
report.to_dict()          # works — same keys

# v3 ALSO has
report.score              # 0-100 quality score
report.to_dict()["score"] # same value
```

Existing v2 callers don't break. The new `score` field is purely additive.

### Recommender ranking now consults the decisions ledger

The 5 ranking lanes (`_lane_style`, `_lane_palette`, `_lane_type`, `_lane_motion`, `_lane_brands`) now read `.ux/decisions.jsonl` and bump entries that have shipped clean before.

**Cold start safe:** below 3 priors per `(industry, ui_type)` bucket, no-op. Behaves exactly like v2.

**To opt out of all logging:**

```bash
UXSKILL_NO_LOG=1 uxskill recommend   # env var, all commands honor it
# or
uxskill recommend --no-log            # per-call flag
```

### `compute_axes()` is a new dependency for evaluators

`score_tone_match(synth_axes, brief_axes)` is back-compatible but **prefer the new signature**:

```python
# v2 — still works
score = score_tone_match(synth_axes, brief_axes)

# v3 — recommended (independent ground truth, breaks self-grading)
score = score_tone_match(synth_axes, brief_axes={}, brief_tags=["warm", "bold"])
```

When `brief_tags` is passed, the legacy `brief_axes` path is bypassed in favor of an independent expectation table. See [[Decisions-Ledger-and-Learning]] for the reasoning.

## What got DEPRECATED (nothing yet, but plan ahead)

v2's `brief_axes` cosine-distance path for `score_tone_match` will be removed in v4. The fallback exists for compatibility only; new code should pass `brief_tags`.

## v3 mental model shift

### v2 mental model

```
brief → recommender picks brand from catalogue → tokens
brief → recommender picks style from catalogue → tokens
brief → recommender picks palette from catalogue → tokens
```

Output looks like one specific brand. Catalogue is a menu.

### v3 mental model

```
brief → 7-axis derivation → 8 brand exemplars → vocabulary distillation
                                                       ↓
                                             axis-weighted mixing → tokens

Each call's tokens are LOGGED. Recommender reads the log on next call and
bumps candidates that have shipped clean before.
```

Output looks like no specific brand. Catalogue is training data.

## Migrate piece by piece

You don't have to switch all at once. Workflow that works fine in v3:

1. **Keep using `recommend()`** — it now consults the decisions ledger automatically (cold-start safe, transparent).
2. **Try `synthesize()` for new briefs** — see if the output feels different from `recommend()`.
3. **Wire `/ux-evolve` after `/ux-design`** to get auto-polish — no other changes needed.
4. **Open `.ux/stats.html`** weekly to see what your install has learned.
5. **Eventually replace the legacy `score_tone_match(brief_axes)` call sites** with `brief_tags=` calls (5-minute change per file).

## Disabling v3 behavior entirely

If you want pure v2 behavior, set:

```bash
export UXSKILL_NO_LOG=1   # no decisions written, no re-rank
```

The recommender will behave exactly as it did in v2.0.0.

## Test suite migration

v2 test files (`tests/test_linter.py`, `tests/test_mcp.py`, `tests/test_recommender.py`, `tests/test_persist.py`, `tests/test_smoke.py`) all still pass under v3 with these tiny tweaks:

- `tests/test_smoke.py` — assertion `__version__.startswith("2.")` becomes `"3."`
- `tests/test_mcp.py` — `expected_tools` set grows from 15 to 18 (add the 3 new tool names)

That's it. The v2 tests continue to validate v2 behavior. The new v3 test files (`test_decisions.py`, `test_synthesizer.py`, `test_layout.py`, `test_typography.py`, `test_evaluator.py`, `test_evolve.py`, `test_v3_fixes.py`) validate the new modules.

Total suite: **223 tests pass.**

## Issues you might hit

### "ImportError: cannot import name 'synthesize' from 'engine'"

Make sure you're on v3.0.0:

```bash
pip install --upgrade uxskill
python -c "import engine; print(engine.__version__)"  # should print 3.0.0
```

### "My CI started writing to .ux/decisions.jsonl"

Set `UXSKILL_NO_LOG=1` in your CI environment:

```yaml
env:
  UXSKILL_NO_LOG: 1
```

Or add `--no-log` to your CI calls.

### "Recommender returns different results than before"

Expected: after 3+ matching priors in the bucket, the recommender bumps past winners. This is the intentional v3 behavior. To revert to v2 ranking, set `UXSKILL_NO_LOG=1` (disables both writing AND reading the ledger).

### ".ux/decisions.jsonl is in my git status"

Add to `.gitignore`:

```
.ux/
```

The v3 install assumes `.ux/` is gitignored. We may add an automatic check in v3.1.

## Why the major version bump

Per SemVer, v3.0 is justified because:

- New public modules (`engine.synthesizer`, `engine.layout`, `engine.typography`, `engine.evaluator`, `engine.evolve`, `engine.decisions`)
- New CLI commands (`synthesize`, `evolve`)
- New MCP tools (3 added)
- `LintReport.score` field added
- Default recommender behavior changed (now consults decisions ledger by default, even though cold-start safe)

We could have called this v2.1.0 since all v2 APIs still work. We didn't because the conceptual shift (templates → training data) deserves the bump.

## Roll back to v2 if needed

```bash
pip install uxskill==2.0.0
```

v2.0.0 is on PyPI as `2.0.0` stable. You can pin to it and roll forward to v3 later when ready.

## Related

- [[v3-The-Brain]]
- [[Synthesizer-7-axes]]
- [[Three-Modes-Explained]]
- [[Decisions-Ledger-and-Learning]]
