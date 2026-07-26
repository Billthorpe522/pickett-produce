# Pickett Produce — Photo Slot Map

When you send photos to Bill, name them with this convention and drop them in `images/`:

| Slot | Filename | Goes in section | What fits best |
|---|---|---|---|
| **A** | `slot-a-morels-hero.jpg` | Morels section (large) | Morels in hand, basket of morels, forest floor |
| **B** | `slot-b-foraging.jpg` | Morels section (small) | Brady/Bryce foraging, dawn hike, camping |
| **C** | `slot-c-produce.jpg` | Gallery slot 3 + visit card hero | Today's harvest on the stand table |
| **D** | `slot-d-family.jpg` | Gallery slot 6 (the brothers) | Brady & Bryce together, ideally at farm |
| **E** | `slot-e-market.jpg` | Gallery slot 2 + 8 | Orange canopies, downtown Oshkosh |
| **F** | `slot-f-story.jpg` | Our Story section hero | New stand/farm portrait (replaces hotlinked Wix photo) |
| **G** | `slot-g-hero.jpg` | Hero background (full-screen) | Killer 2026 stand shot |
| **H** | `slot-h-seasons.jpg` | Gallery slot 7 | Greenhouse, winter growing, or seasonal context |

**Recommended image specs:**
- Width: 1600px+ for hero/featured (will downscale)
- Width: 800px for gallery items
- Format: `.webp` preferred (smaller), `.jpg` fine
- Aspect: landscape (3:2 or 4:3) for most, portrait (4:5) for Slot A/B

**Failing image fallback:** Every `<img>` has an `onerror` handler that swaps in a colored SVG placeholder with the slot label. So if you don't upload yet, the site still looks intentional — just placeholder-colored boxes labeled "Slot 1 — hero stand" etc.

**When you ship new photos:**
1. Drop them in `/images/` with the names above
2. Refresh the live site — the new images load automatically (no HTML edit needed if filenames match the slot map)
3. If you want a different filename, edit the `src="..."` in `index.html` at the matching SLOT comment

---

## Quick rules
- Don't rename the slot prefix (`slot-a-`, `slot-b-`, etc.) — the onerror SVG fallbacks key off the comment
- Don't remove the SVG fallback — it's what makes the site look intentional while photos are pending
- Files larger than 2 MB get a yellow flag in Lighthouse — compress before uploading if you can