# CS2 Item Icons

A lookup of Counter-Strike 2 item market names to their Steam CDN icon URLs.

- **19,322** icons
- Scraped from CSGORoll item lists - by design of the platform, only items worth **1 coin or more** are included.
- CS2 items only - non-CS2 entries (e.g. Dota 2) are excluded.
- Keys are full market (hash) names, including wear, e.g. `AK-47 | Redline (Field-Tested)`. Doppler phases use suffix form, e.g. `★ Karambit | Doppler (Factory New) - Phase 2`.

## File format

`cs2-item-icons.json` — a single JSON object mapping market name -> full icon URL:

```json
{
  "AK-47 | Redline (Field-Tested)": "https://community.steamstatic.com/economy/image/...",
  "★ Karambit | Doppler (Factory New) - Phase 2": "https://community.steamstatic.com/economy/image/..."
}
```

Keys are sorted alphabetically for stable diffs. URLs point at the Steam economy image CDN.
