# DCLM Belgium Church Calendar 2027

The church calendar for Deeper Christian Life Ministry Belgium, published with GitHub Pages.

Everything is in one file: `index.html`. There is nothing to build or install.

## Changing the calendar in VS Code

1. Open `index.html`.
2. Search (Ctrl+F / Cmd+F) for `"events": [`. Each programme is one entry in that list.
3. Add, change or delete an entry (see below), save, then commit and push. The website updates within a minute or two.

Keep the commas: every entry ends with `},` except the very last one in the list, which ends with `}`.

### One entry

```json
{"id": "e-power-hour-2027-01", "title": "Power Hour", "start": "2027-01-10", "end": "", "scope": "national", "assembly": "", "mode": "online", "time": "", "venue": "", "notes": "", "tentative": false},
```

| Field | What to put |
|---|---|
| `id` | Any unique text, no spaces (e.g. `e-retreat-2027-03`) |
| `title` | The programme name |
| `start` | First day, `YYYY-MM-DD` |
| `end` | Last day for programmes lasting several days, otherwise `""` |
| `scope` | `national`, `antwerp`, `brussels` or `aalst` |
| `assembly` | `""` for the whole region; one assembly only: `antwerp`, `turnhout`, `brussels`, `leuven`, `aalst` or `gent` |
| `mode` | `physical`, `online`, `hybrid` or `abroad` |
| `time` | e.g. `"18:00–20:00"` (gives a timed Google Calendar entry), or `""` |
| `venue` | Venue or online link, or `""` |
| `notes` | Anything members should know, or `""` |
| `tentative` | `true` shows a dashed label with "?" until the date is confirmed |

Optional extras already used in the file:

- `"perRegion": true` on a national programme that each region holds separately (shown as R-C).
- `"hidePrefix": true` hides the assembly/region tag (e.g. "ANT") in front of the name.
- `"whoText": "..."` replaces the "Who" line in the programme details.
- `"series": "..."` links repeating dates, so they can be deleted together.

### Codes shown on the calendar

| Code | Meaning |
|---|---|
| P-C / O-C / H-C | National: in person / online / hybrid |
| R-C / O-R / H-R | Regional: in person / online / hybrid |
| P / O / H | One assembly only (assembly shown first, e.g. TUR) |
| A | Abroad |

### Theme

Search for `"theme":` near the top of the events data and change the text.

## Notes

- Editing on the page itself ("Edit calendar") only works inside Claude. Here, all changes are made in `index.html`.
- "Download PDF" and "Add to Google Calendar" work for every visitor.
- This repository is public, so anyone with the link can see the calendar.

## Installing on a phone

Open the site, then:

- **Android (Chrome):** ⋮ menu → **Install app** (or **Add to Home screen**).
- **iPhone (Safari):** Share button → **Add to Home Screen**.

The app files are `manifest.webmanifest`, `sw.js` and the `icon-*.png` / `apple-touch-icon.png` images. The app always loads the latest version when online.
