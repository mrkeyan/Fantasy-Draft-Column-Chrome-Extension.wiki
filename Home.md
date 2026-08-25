
# Yahoo Fantasy Draft Rounds

> [!NOTE]
> This is an independent, fan-made Chrome extension. It is not affiliated with, endorsed by, or sponsored by Yahoo.

A Chrome extension that displays a player’s **draft round** directly in Yahoo Fantasy Baseball and Football by replacing the existing **Salary** column on supported roster and keeper pages.

Draft results are scraped from the Yahoo Draft Results page and stored **locally in the browser**, separately for every sport and league. No Yahoo credentials or league data are sent to an external server.

## Contents

- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Supported pages](#supported-pages)
- [Data storage](#data-storage)
- [Project structure](#project-structure)
- [Permissions and privacy](#permissions-and-privacy)
- [Troubleshooting](#troubleshooting)
- [Limitations](#limitations)
- [Roadmap](#roadmap)

## Features

- [x] Supports Yahoo Fantasy **Baseball** and **Football**
- [x] Scrapes draft rounds from Yahoo’s Draft Results page
- [x] Saves mappings independently by sport and league ID
- [x] Displays draft rounds in the Yahoo **Salary** column
- [x] Supports your roster and other managers’ roster pages
- [x] Supports Baseball batter and pitcher tables
- [x] Supports Football’s multiple roster tables
- [x] Supports Football **Set Keeper** pages
- [x] Supports NFL D/ST entries through normalized team URL slugs
- [x] Shows `—` when a player was undrafted or no mapping is available
- [x] Shows the number of saved player mappings in the extension popup
- [x] Deletes draft data for the current league without affecting other leagues

## Installation

This project is currently installed as an **unpacked Chrome extension**.

1. Download this repository as a ZIP file, or clone it:

   ```bash
   git clone https://github.com/<your-github-username>/<your-repository-name>.git
   ```

2. Open Chrome and navigate to [`chrome://extensions`](chrome://extensions).
3. Enable **Developer mode** in the upper-right corner.
4. Click **Load unpacked**.
5. Select the directory that directly contains `manifest.json`.
6. Optionally pin the extension from Chrome’s Extensions menu.

> [!IMPORTANT]
> Select the project folder itself—not a parent folder and not a ZIP file. Chrome must be able to find `manifest.json` at the selected folder’s root.

### Reload after changes

After editing any extension file:

1. Return to [`chrome://extensions`](chrome://extensions).
2. Click the reload icon on **Yahoo Fantasy Draft Rounds**.
3. Refresh the Yahoo Fantasy tab.

## Usage

### 1. Scrape draft results

1. Open your Yahoo league’s **Draft Results** page.
2. Click the extension icon.
3. Confirm that the popup title says **Draft Round Scraper**.
4. Click **Scrape Draft Data**.
5. Confirm that the popup reports a saved-player count.

Repeat this once for each league. The extension reads the league ID from the Yahoo URL, so one league’s draft mappings do not overwrite another’s.

### 2. View draft rounds

1. Open your roster, another manager’s roster, or a supported keeper page.
2. Refresh the page after scraping the league’s draft results.
3. The Yahoo **Salary** column displays each available draft round.

| Display | Meaning |
|---|---|
| `1`, `2`, `15`, etc. | The player’s saved draft round |
| `—` | Undrafted, unavailable in the saved mapping, or draft results need to be scraped again |

### 3. Delete saved data

1. Open the extension popup while viewing a page in the applicable league.
2. Review the saved-player count.
3. Click **Delete Draft Data**.
4. Confirm the deletion prompt.

> [!WARNING]
> Deletion affects the current sport and league only, but it cannot be undone. Re-scrape the Draft Results page to restore the mapping.

## Supported pages

### Baseball

| Page | URL pattern |
|---|---|
| Draft Results | `https://baseball.fantasysports.yahoo.com/b1/<leagueId>/draftresults` |
| Team roster | `https://baseball.fantasysports.yahoo.com/b1/<leagueId>/<teamId>` |

Example:

```text
https://baseball.fantasysports.yahoo.com/b1/57366/7
```

### Football

| Page | URL pattern |
|---|---|
| Draft Results | `https://football.fantasysports.yahoo.com/f1/<leagueId>/draftresults` |
| Team roster | `https://football.fantasysports.yahoo.com/f1/<leagueId>/<teamId>` |
| Set Keeper | `https://football.fantasysports.yahoo.com/f1/<leagueId>/<teamId>/keepers` |

Example:

```text
https://football.fantasysports.yahoo.com/f1/193634/9/keepers
```

## Data storage

The extension uses `chrome.storage.local`; saved data remains in the user’s local Chrome profile.

| Sport | League ID | Storage key example |
|---|---:|---|
| Baseball | `57366` | `draftRounds_mlb_57366` |
| Football | `193634` | `draftRounds_nfl_193634` |

### Standard players

Most players are saved by Yahoo Fantasy player ID:

```json
{
  "10918": 2,
  "62137": 15
}
```

### NFL D/ST entries

Yahoo’s Football Draft Results page may use a team URL rather than a numeric player ID for a defense. The extension stores a normalized team-slug fallback:

```json
{
  "team:la-rams": 14
}
```

This supports roster/keeper entries such as the Los Angeles Rams D/ST when the numeric roster ID differs from the Draft Results markup.

## Project structure

```text
.
├── manifest.json       # Manifest V3 extension configuration
├── content.js          # Replaces Salary cells on Yahoo roster and keeper tables
├── popup.html          # Extension popup interface
├── popup.js            # Draft scraper, saved-data controls, popup logic
├── styles.css          # Optional visual styling for replaced cells
├── background.js       # Optional service worker
└── README.md
```

## Permissions and privacy

The extension should request only the permissions needed for local storage, active-tab scripting, and Yahoo Fantasy access:

```json
{
  "permissions": ["storage", "scripting", "tabs"],
  "host_permissions": [
    "https://baseball.fantasysports.yahoo.com/*",
    "https://football.fantasysports.yahoo.com/*"
  ]
}
```

### Privacy commitments

- The extension runs only on the Yahoo Fantasy sites listed in `manifest.json`.
- Draft mappings are stored locally in Chrome extension storage.
- The extension does not send draft mappings to an external server.
- The extension does not request, collect, or store Yahoo credentials.

> [!TIP]
> Before sharing this extension, keep the permissions narrow and explain exactly what data is read and stored. It makes the project easier for league mates to trust.

## Troubleshooting

### No draft round appears

- Confirm that you scraped Draft Results for the **same sport and league ID** as the page you are viewing.
- Open the extension popup and verify its saved-player count.
- Reload the extension at [`chrome://extensions`](chrome://extensions) after code changes.
- Refresh the Yahoo Fantasy page.
- Open DevTools Console and look for messages beginning with `[DRAFT ROUND]`.

### A player shows `—`

- The player may have been undrafted.
- The saved mapping may be incomplete or stale.
- Re-scrape the league’s Draft Results page.
- For Football D/ST, verify the scraper saved a key such as `team:la-rams`.

### The wrong column changes

Yahoo uses different table structures for your own roster, other managers’ rosters, and keeper pages. The extension calculates the Salary body-cell position from the final header row and respects `colspan` values.

If Yahoo changes a layout:

1. Inspect the affected table’s `<thead>` and `<tbody>` in DevTools.
2. Verify `findSalaryColumn()` returns the body-cell index for **Salary**.
3. Verify `findSalaryCell()` selects the corresponding direct `<td>`.
4. Reload the extension and refresh the Yahoo tab.

### The content script does not run

Confirm that `manifest.json` contains appropriate content-script match patterns:

```json
"matches": [
  "https://baseball.fantasysports.yahoo.com/b1/*",
  "https://baseball.fantasysports.yahoo.com/b1/*/*",
  "https://football.fantasysports.yahoo.com/f1/*",
  "https://football.fantasysports.yahoo.com/f1/*/*"
]
```

After editing `manifest.json`, reload the extension and refresh the Yahoo page.

## Limitations

- Yahoo can change its page structure at any time, requiring selector updates.
- The extension currently uses Yahoo’s Salary column as its display location.
- A drafted player must be present in the saved Draft Results mapping to show a round.
- D/ST support relies on team URL slugs when Yahoo’s Draft Results page does not expose a numeric fantasy-player ID.
- Draft mappings are local to the Chrome profile unless manually exported or shared.

## Roadmap

- [ ] Display overall draft pick alongside round: `Rd 2 · Pick 17`
- [ ] Add drafting manager/team to a hover tooltip
- [ ] Add a configurable keeper-cost calculator
- [ ] Save scrape timestamps and validate expected teams, rounds, and picks
- [ ] Add import/export for league mappings
- [ ] Add an options page for display preferences and column selection
- [ ] Support a Chrome Web Store unlisted release for easier installs and updates

## Contributing

Bug reports and pull requests are welcome.

When reporting a Yahoo layout issue, include:

1. The sport and page type (roster, opponent roster, keeper, or Draft Results).
2. A sanitized HTML snippet for the table header and one affected player row.
3. Relevant `[DRAFT ROUND]` console output.
4. The expected draft-round result.

## License

Add a license before distributing the project broadly. For a permissive open-source project, consider the [MIT License](https://choosealicense.com/licenses/mit/).