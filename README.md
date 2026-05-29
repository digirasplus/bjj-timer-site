# Landing Site — BJJ Round Timer

Marketing landing page for `digirasplus/bjj-timer-site` GitHub Pages.

**Live URL:** https://digirasplus.github.io/bjj-timer-site/

## Files

| File | Purpose |
|---|---|
| `index.html` | Self-contained landing page (inline CSS, no external deps). Hero + features grid + screenshot carousel + privacy strip + footer. Brand-styled dark + Crimson + Sora-like system fonts + MarkA SVG logo. |
| `screenshots/0[1-6]-*.png` | 6 phone screenshots (1170×2532) for the gallery. |
| `icon.png` | 512×512 app icon, used for Open Graph preview. |
| `README.md` | This file. |

## Update procedure

When the app launches in Play Store, update the hero CTA:

1. Change `Coming soon to Google Play` → `Get it on Google Play`
2. Replace the eyebrow chip with the official [Play Store badge](https://play.google.com/intl/en_us/badges/) linking to the Play Store listing
3. Optional: add a "What's new" section after each release

When new screenshots are added (e.g., dark/light mode variants):
1. Drop new PNGs in `screenshots/`
2. Add `<figure class="ss-item">` blocks in the screenshots section
3. Commit + push → GH Pages auto-deploys

## Same convention as privacy site

This is a separate repo to avoid breaking the existing `bjj-timer-privacy` URL. Pattern:

- `digirasplus/bjj-timer-privacy` (PUBLIC) → privacy policy
- `digirasplus/bjj-timer-site` (PUBLIC) → marketing landing page
- `digirasplus/bjj-round-timer` (PRIVATE) → app source code

Future digiras apps follow the same triplet.
