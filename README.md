# jstack

Agent skills for reviewing UI changes.

## Install

```sh
npx skills add stablyai/jstack --skill ui-review
```

## ui-review

> Show me the broken layouts in checkout. Let me compare the fixes before we ship.

Your agent captures matching before and after screenshots and starts a private review on localhost. The viewer needs Python 3.10+ and a browser.

Press **1** for side by side, **2** for slider, **3** for flip. **Space** swaps versions. Mark **T** to take, **S** to skip or **R** to request changes. **N** adds a note.

Decisions save locally. Use **Decisions → Copy for AI** to hand them back to your agent.

[MIT](LICENSE)
