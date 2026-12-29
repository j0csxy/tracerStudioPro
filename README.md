# Tracer Studio Pro

Trace barangay boundaries on a map, or start from the shapes of all 572 barangays of Bulacan.

## Open it

Keep these files together in one folder and open `barangay_tracer_studio_pro.html`.

| File | What it is |
|---|---|
| `barangay_tracer_studio_pro.html` | The tracer |
| `bulacan-areas.js` | The barangay shapes, grouped into 24 cities and towns |
| `barangay_tracer.json` | A saved project: Fatima I to V, traced by hand |

If the streets say "Access blocked", the page was opened straight from disk and OpenStreetMap refused it. Open it through a web address instead: Live Server in VS Code, or GitHub Pages for this repository.

## City areas

1. **Pick a city or town** in the sidebar. Every barangay in it lights up. "All of Bulacan" shows all 24 places: point at one to light it up, click to open it.
2. **Load** turns its barangays into layers you can edit, save and export. Barangays you traced yourself stay as they are. To add only one, click it on the map in Select mode.
3. **Highlight** turns the light on and off.

One project holds one city, because layers are told apart by name and many towns share names such as San Roque. Loading another city asks before it removes the layers that are open, so save first if you changed something.

## Before you use the shapes

- **They are indicative, not legal boundaries.** For anything official, ask the city or municipal assessor or the Land Management Bureau.
- **Keep the credit when you publish them.** The shapes come from NAMRIA and PSA, published by OCHA (November 2023, CC BY-IGO 3.0). Every export writes this down. A shape you change is marked "edited", and one you trace again counts as your own.
- **A layer holds one outline.** Six barangays that lie in several pieces become one layer per piece, such as "Pamarawan (piece 2)". Lico in San Rafael has a gap inside it that the tracer cannot show, so only its outer line is loaded.
