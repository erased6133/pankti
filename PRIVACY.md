# Pankti Privacy Policy

**Last updated:** v1.1.12  
**Project Home & Issue Tracker:** [https://github.com/erased6133/pankti](https://github.com/erased6133/pankti)

## The Short Version
**Pankti collects zero personal data, makes zero network requests, and runs 100% locally inside your browser.**

## What Pankti Does NOT Do
- **No external servers or analytics:** Pankti never transmits your browsing history, page content, URLs, preferences, or diagnostic logs anywhere.
- **No accounts, ads, or third-party scripts:** Pankti has zero third-party runtime dependencies and makes zero outbound connections.
- **No broad permissions on install:** Pankti only requests access to an individual website when you explicitly enable **Auto-On** for that website (or if you explicitly choose *All Websites* for the Floating Button).

## What Pankti Stores Locally on Your Device
All data stays strictly inside your browser's local extension storage:
1. **Your Preferences & Profiles:** Global settings, Visual Profiles (color palettes), Folders, Tags, Site Profiles (domains, reading preferences, picked page areas, Site Rules), and Blocklists.
2. **Smart Engine (Self-Learning) Patterns:** Stored separately on your device using **anonymous layout patterns and one-way domain hashes**—never full URLs, never page titles, never article text, and excluded from regular settings backups. You can inspect or clear this data anytime via **Settings → Advanced Settings → Smart Engine → Export Engine Data / Reset**.
3. **Rule Health Alerts:** Tracks locally whether a saved rule stopped matching on a redesigned site so Pankti can show the `! Issues` badge.

## Private Browsing / Incognito Windows
- **Saving site settings in Private Windows is OFF by default.**
- **Anonymous Smart Engine learning in Private Windows is strictly OFF by default.**
- **Site Snoozes in Private Windows** apply only to that private tab in temporary session memory and vanish when the tab or browser closes.

## Optional Diagnostic Logging
- **OFF by default.** When enabled for troubleshooting, Pankti stores up to 200 timing and decision events in temporary session memory only (website domain names only—never full URLs, never article text, never Private Windows). It clears automatically when you turn it off or close your browser.

## Questions or Security Reports
If you have any privacy or security questions, please open an issue at [https://github.com/erased6133/pankti/issues](https://github.com/erased6133/pankti/issues).
