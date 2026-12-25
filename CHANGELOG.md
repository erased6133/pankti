# Pankti Changelog

All notable releases of **Pankti** are documented here.  
Project Home & Issue Tracker: [https://github.com/erased6133/pankti](https://github.com/erased6133/pankti)

---

## v1.1.12 (Current Release)
- **Self-Learning Smart Engine (6/6 Pattern Buckets Live):**
  - Learns anonymous, reusable layout patterns locally across **Main Text**, **Subtle Dim**, **Strong Dim**, **Protected / Never-Dim**, **Article Markers**, and **Non-Reading Paths** across 5 page regimes (*News*, *Blog*, *Docs*, *Forum*, *General*).
  - Includes per-rule modernity scoring, gibberish/brittle-rule quarantine, 4-check anti-mislabeling filter, two-speed confidence gating, negative-feedback confidence decay, auto-seeding from existing customized Site Profiles, **Export Engine Data**, and **Reset**.
  - All 3 automatic smart toggles (*Auto-apply learned Strong Dim clutter*, *Auto-skip learned non-reading pages*, *Use learned article containers fallback*) are **OFF by default** and never override your saved Site Profiles.
- **Smarter Focus Dimming & `Protect` Child Shielding:**
  - Out-of-the-box **Subtle Dim** pre-highlights detected page clutter live when opening **Pick Areas** (and pressing `Esc` cancels without saving).
  - **Protect** areas now stay bright even when an outer container around them is dimmed.
- **Unified 2-Column `✨ Survey` (`Survey Site Rules` & `Survey Websites`):**
  - Lists **all** open browser tabs (no 15-tab limit) with live Search, multi-select **Websites** filter, **Active tabs only**, **Current window only**, and **Select All / Clear**—plus pasted links scanned in safe background batches that never close your own tabs.
- **Automatic Rule Health Check (`! Issues`):**
  - Quietly detects when a website redesign breaks your saved rules and surfaces an amber `!` badge in the Floating Button, Popup (`! Issues` slide-over), and Site Profiles **Issues Hub**.
- **Fullscreen-Aware Floating Button:**
  - Automatically hides when any video or page element enters **Fullscreen**, as well as during **Global Pause** and **Site Snooze**.
- **Multi-Select Filters, Searchable Modals & Streamlined UI:**
  - Upgraded **Status** (including *Open Tabs Only*), **Tags**, **Visual Profiles Filter**, and **Survey Websites** filters to multi-select checkbox popovers with **Clear** and **× Reset Filters**.
  - Added search to Survey, Manage Tags, Bulk Tagging, Clean Unused Palettes, and Linked Site Profiles popovers.
  - Compacted **Settings** (side-by-side **Floating Button** and **Page Dimming & Frame**, live color dots next to Light/Dark defaults, live Full Backup summary, gentle transitions, and verified WCAG AA contrast across all 24 UI themes).
  - Replaced the cramped inline Popup Site Rules panel with **`Site Rules ↗`** (jumping straight to Settings with a 1-click quick-approval banner) and removed 6 redundant legacy toggles.
  - Finalized permanent GitHub links (`README.md`, `USER_GUIDE.md`, `PRIVACY.md`, `CHANGELOG.md`, manifest `homepage_url`, and Settings footer links).

## v1.0.23
- Initial MV3 dual-target release for Firefox Desktop & Chrome/Chromium with whole-word line-break anchors, out-of-the-box Subtle Dim, 4-mode visual Pick Areas, 1-Level Folders, unlimited Tags, 24 Light-to-Dark UI themes, and bidirectional Import / Export.
