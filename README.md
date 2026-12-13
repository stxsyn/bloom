# Bloom v1
A free, local-first personal planner. No account or API key needed.

## Publish for free
1. Unzip the download on a computer. Create a free GitHub account.
2. Create a new public repository named bloom. Upload the contents of this folder (not the enclosing folder) using Add file > Upload files. Commit.
3. In repository Settings > Pages, choose Deploy from a branch, main, / (root), then Save. Open the published HTTPS address shown there.
4. On iPhone, open that address in Safari, Share > Add to Home Screen. Open once online to cache the app. Microphone requires permission and HTTPS.

## Local testing
With Python installed, open a terminal in this folder and run `python -m http.server 8000`. Open http://localhost:8000. Do not rely on opening index.html directly for offline or microphone support.

## Data and limits
Data is stored in browser localStorage, not on GitHub. It is not encrypted, may be cleared by the browser, and is not synchronized. Export backups frequently via Settings. Do not upload backups to a public repository. Media is limited to 1.5 MB per file and total browser quota is small. Calendar import reads individual VEVENT start dates and titles; recurring events and timezones are not expanded. Export an ICS file from your calendar or TimeEdit first. No live calendar feed. Timer is basic and may pause/throttle in background. Tracker colours are customizable when adding categories; no full tracker editor yet. Rewards are basic streak indicators. Affirmations are user-authored, not AI-generated. Voice brain dumps are audio, not transcription.

## Future integration
The state is a versioned JSON snapshot (localStorage key bloom-v1). For Supabase, migrate to authenticated per-user tables with row-level security, private media buckets, and conflict-aware synchronization. Never embed a service-role key. No Supabase account, login, cloud sync or direct Dot integration is implemented. Dot tab supports manual planner-only export and pasting recommendations. A direct integration requires verifying supported authorization and API capabilities. Do not grant access to private journal data by default.

## Testing
JavaScript syntax checked with Node. Browser/device behavior still needs testing, especially microphone, offline installation and iOS storage.
