# DS Pulse

Creator sponsorship intelligence for talent agencies. Scan sponsorship history across a roster of channels, get ranked brand-fit recommendations with the reasoning shown, and manage the whole deal workflow from one desktop app.

Built by Domera Space.

## What it does

- Scans real sponsorship history across channels and detects brand deals from video descriptions
- Ranks which brands fit a given creator, with an explainable score, not a black box
- Tracks a portfolio of channels: momentum, forecasts, shared-sponsor opportunities
- Finds channels matched to a brand you're trying to sell into
- Generates PDF rate cards
- Detects niches, sizes, and tags automatically, with a training tab to correct mistakes

## Install

Go to **Versions** on the right side of this GitHub page, open the latest release, and download:

- `DS Pulse.exe` - the app
- `DS Pulse.exe.sig` - its signature, keep it next to the exe, the app checks it on update

Run `DS Pulse.exe`. No install, no Python, nothing else needed.

## Setup

1. Launch the app.
2. Add a YouTube Data API key in Settings. Get one free from the [Google Cloud Console](https://console.cloud.google.com/) (YouTube Data API v3).
3. Add a channel to start scanning.

Your data (`config.json`, `creators.json`, `sponsor_db.json`) lives in your OS app-data folder, nothing leaves your machine except calls to the YouTube API.

## Free vs Paid

| | Free | Paid |
|---|---|---|
| Creator Database | ✅ | ✅ |
| Calculations | ✅ | ✅ |
| Portfolio Tracker | ✅ | ✅ |
| Training (fix mis-detected brands/niches) | ✅ | ✅ |
| Sponsor Tracker | ❌ | ✅ |
| Sponsors Database | ❌ | ✅ |
| Niches editor | ❌ | ✅ |
| Model Tuner | ❌ | ✅ |
| Branding on rate cards | DS Pulse logo | Your own logo |

Free Edition runs the same codebase on the same data, the brand-matching and recommendation engine is not gimped. Paid unlocks the sponsor-scanning and tuning tools underneath it.

Activate a license from Settings → License. One key, one machine at a time, deactivate anytime to move it.

## License

Paid version be found on [pulse.domeraspace.com](https://pulse.domeraspace.com)

## Usage

- **Creator Database** - your roster, one row per channel
- **Calculations** - rate estimates and channel stats
- **Sponsor Tracker / Sponsors Database** - scanned sponsor history across every channel you track
- **Niches** - auto-detected niches per creator, editable
- **Lead Finder** - search channels by brand fit
- **Model Tuner** - adjust how the scoring model weighs signals
- **Tracker** - portfolio dashboard: momentum, forecasts, shared sponsors across your roster


