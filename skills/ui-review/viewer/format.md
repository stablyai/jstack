# review.json

Use a JSON array in review order, one object per independent decision.

```json
[
  {
    "id": "UI-01",
    "area": "Checkout",
    "type": "fix",
    "title": "Pay is clipped at 320 px",
    "caption": "The actions stack so the full Pay button fits.",
    "before": "UI-01-before.png",
    "after": "UI-01-after.png"
  }
]
```

All fields are required. Use `fix` for broken behavior or layout and `polish` for visual preferences. Use unique uppercase IDs with digits and hyphens, up to 32 characters. PNG paths are relative to the review folder. Dimensions must match.

Keep IDs stable. Retain existing rows and restart the server after updating the manifest or images. Leave the generated key and decision files untouched. Keep review material private.

Both launchers accept `--port 8080` and choose a free port by default. Stop the server with Ctrl+C. Reopen the same folder with either runtime to resume. If a crash leaves a `.decisions.lock` directory, stop all servers using that folder before removing the empty lock directory.
