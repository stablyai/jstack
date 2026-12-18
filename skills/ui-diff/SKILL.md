---
name: ui-diff
description: Before-and-after screenshot review for UI changes
---

1. Reproduce with seeded data. Capture baseline PNGs before editing. Keep fixes separate from polish and map stable IDs to reversible hunks. Isolate review-only work.
2. Inspect matched screenshots at normal and narrow sizes. Exercise long content, larger text and error states. Check dialog actions stay stable. Drop duplicates and regressions.
3. Write [review.json](viewer/format.md) beside the PNGs in a private folder outside the repo. Optionally estimate design confidence from visual checks and regression risk from shared code and untested flows. Omit unsupported scores.
4. From this skill directory run `node viewer/serve.mjs <folder>` (Node 22+) or `python3 -B viewer/serve.py <folder>` (Python 3.10+) in the background. Honor runtime preferences. Share the printed local link and keep it running.
5. When asked, apply only `take` IDs from the latest decisions or export. Preserve skipped and undecided work. Rework `revise` separately for review. Resolve shared hunks individually and verify the combined result. Publish or merge only when authorized.
