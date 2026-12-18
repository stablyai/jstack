# jstack

Agent skills for reviewing UI changes.

## Install

```sh
npx skills add stablyai/jstack --skill ui-diff
```

## ui-diff

> Show me the broken layouts in checkout. Let me compare the fixes before we ship.

Your agent captures matching before and after screenshots and starts a private review on localhost. Choose Node.js 22+ or Python 3.10+. Both use only the standard library.

To reopen a [review folder](skills/ui-diff/viewer/format.md), run either command from the repo root and open the printed URL.

```sh
node skills/ui-diff/viewer/serve.mjs ./review
python3 -B skills/ui-diff/viewer/serve.py ./review
```

Press **1** for side by side, **2** for slider, **3** for flip. **Space** swaps versions. Mark **T** to take, **S** to skip or **R** to request changes. **N** adds a note.

Decisions save locally. Use **Decisions → Copy for AI** to hand them back to your agent.

[MIT](LICENSE)
