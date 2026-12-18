---
name: ui-review
description: Build a local before-and-after screenshot review for UI changes, or apply its selected fixes. Use when the user wants to compare designs, triage visual bugs or approve changes individually.
---

1. Reproduce the user's flow with seeded data. Inspect screenshots at normal and constrained sizes. Prioritize lost actions, collisions and clipping. Check long content, text scaling and loading or error states where relevant.
2. Capture the baseline before editing. Keep proposals reversible and map each stable ID to its files and hunks in a private work log. Separate functional fixes from polish. If asked only to review, keep experiments isolated.
3. Compare real PNGs at identical viewport, scale, theme and state. Inspect both images. Drop duplicates, unrelated differences and regressions. Exercise the interaction. For dialogs, check that validation and expanding details leave actions reachable and stable.
4. In a private folder outside the repo, write [review.json](viewer/format.md) beside the PNGs. From the skill directory, run `node viewer/serve.mjs <folder>` (Node 22+) or `python3 -B viewer/serve.py <folder>` (Python 3.10+) in the background. Use the requested runtime or whichever is available. Give the user the printed loopback link. Keep it running for review.
5. When asked to apply feedback, read the latest `decisions.json` or supplied export by ID. Apply only `take`. Preserve `skip` and undecided work. For `revise`, follow the note and show the updated comparison for review. Resolve shared hunks individually and verify the combined result at multiple sizes. Decisions alone grant no permission to publish or merge.
