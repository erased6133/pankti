# Pankti Complete User Guide (v1.1.12)

Welcome to **Pankti**—a powerful, 100% local **self-learning reading engine** that gets smarter the more you use and tinker with it, powering effortless **line-break text coloring** and **distraction-free focus dimming** with zero tracking.

> **Multiple Ways to Read This Guide:**
> - **Just installed Pankti?** Start with [Section 1: 60-Second Quick Start](#1-60-second-quick-start).
> - **Want the big picture & how the self-learning engine works?** Read [Section 2: The Big Picture](#2-the-big-picture--how-the-self-learning-engine-works).
> - **Looking up what a specific button, slider, or toggle does?** Browse the **page-by-page, top-to-bottom reference** in [Sections 4–7](#4-toolbar-popup-quick-menu--top-to-bottom).
> - **Trying to accomplish a specific task?** Jump to [Section 8: Step-by-Step "How Do I…?" Playbooks](#8-step-by-step-how-do-i-playbooks).
> - **Want to get the absolute best out of Pankti?** See [Section 9: Optimum Use & Recommended Setups](#9-getting-the-optimum-use-out-of-pankti).

**Permanent Links:** [GitHub Home](https://github.com/erased6133/pankti) · [Report an Issue](https://github.com/erased6133/pankti/issues) · [Privacy Policy](https://github.com/erased6133/pankti/blob/main/PRIVACY.md) · [Changelog](https://github.com/erased6133/pankti/blob/main/CHANGELOG.md)

---

## Table of Contents

1. [60-Second Quick Start](#1-60-second-quick-start)
2. [The Big Picture & How the Self-Learning Engine Works](#2-the-big-picture--how-the-self-learning-engine-works)
3. [Glossary of Pankti Terms](#3-glossary-of-pankti-terms)
4. [Toolbar Popup (Quick Menu) — Top to Bottom](#4-toolbar-popup-quick-menu--top-to-bottom)
5. [The On-Page Floating Button](#5-the-on-page-floating-button)
6. [Visual Page Tools: Pick Areas & Site Rule Element Picker](#6-visual-page-tools-pick-areas--site-rule-element-picker)
7. [Full Settings Page Reference (All 6 Tabs, In Exact Order)](#7-full-settings-page-reference-all-6-tabs-in-exact-order)
   - [7.1 Quick Guide Tab](#71-quick-guide-tab)
   - [7.2 Settings Tab (Basic & Advanced)](#72-settings-tab-basic--advanced)
   - [7.3 Visual Profiles Tab (Color Palettes)](#73-visual-profiles-tab-color-palettes)
   - [7.4 Site Profiles Tab (Websites, Folders, Tags & Overrides)](#74-site-profiles-tab-websites-folders-tags--overrides)
   - [7.5 Blocklist Tab](#75-blocklist-tab)
   - [7.6 Import / Export Tab](#76-import--export-tab)
8. [Step-by-Step "How Do I…?" Playbooks](#8-step-by-step-how-do-i-playbooks)
9. [Getting the Optimum Use Out of Pankti](#9-getting-the-optimum-use-out-of-pankti)
10. [Privacy, Permissions & Troubleshooting FAQ](#10-privacy-permissions--troubleshooting-faq)

---

## 1. 60-Second Quick Start

Pankti works right out of the box with zero setup and zero broad browser permissions on install:

1. **Color any article right now:** Open any article, click the **Pankti** icon in your browser toolbar, and switch **Active on Tab** ON. Matching whole words at the end of one line and the start of the next gently light up so your eyes never lose their place.
2. **Fade distracting clutter in 1 click:** Click **Dim** right beside *Active on Tab* (or click the outer frosted **Dimming Frame** around the on-page Floating Button). Even on a website you have never configured, Pankti automatically applies **Subtle Dim** to detected non-article clutter (menus, headers, sidebars, footers, promos), and restores full clarity whenever you hover your mouse over them.
3. **Make a favorite website automatic:** Flip **Auto-On** ON in the popup. Your browser asks permission for *that website only* once—and from then on, Pankti activates automatically whenever you visit it.
4. **Skip homepages or feeds on Auto-On sites:** Click **Site Rules ↗** in the popup to jump straight to that website's rules in Settings (with a 1-click quick-approval banner to skip the current path or homepage), or click **`✨ Survey Site Rules…`** to compare open tabs and discover clean rules in seconds.

---

## 2. The Big Picture & How the Self-Learning Engine Works

Most reading extensions either strip a webpage down to a bare reader view (destroying tables, diagrams, footnotes, and typography) or rely on rigid rules that break on modern sites. Pankti is built around **four cooperative layers**:

### Layer 1 — Whole-Word Line-Break Text Coloring
On wide screens, jumping from the right end of one line back to the left start of the next line is where eyes slip, causing you to skip a line or reread the same sentence. Pankti tints **matching whole words** at line wraps with zero layout shift—preserving original fonts, images, tables, footnotes, and clean printing/PDF output across 17+ languages and right-to-left scripts.

![Find the next line with ease — Pankti off vs. Pankti on](images/01-line-anchors.png)

### Layer 2 — 2-Tier Focus Dimming & `Protect` Child Shielding
You can use Coloring and Dimming together or independently:
- **Subtle Dim (`Amber`):** Softly fades secondary clutter (`35%` opacity by default) and restores it to `100%` clarity when hovered. Works out of the box on every unconfigured page.
- **Strong Dim (`Red`):** Strongly fades heavy distractions like sticky banners or promo boxes (`8%` opacity by default, down to `0%`).
- **Protect (`Green`):** Shields specific blocks inside an article—such as pull-quotes, math formulas, tables, or code boxes—so they are **never colored and never dimmed**, even if an outer container around them is dimmed.

![Read without distraction — coloring and dimming together](images/02-read-without-distraction.jpg)

![Just want less clutter? — dimming surroundings while leaving text untouched](images/03-focus-dimming-only.jpg)

### Layer 3 — Per-Site Profiles & Strict 5-Step Site Rules
Pankti follows a clean **1 Website = 1 Site Profile** architecture. Each website can have its own Light/Dark palettes, reading style, picked page areas, Floating Button placement, and strict **5-Step Site Rules** (so **Auto-On** runs on articles and stays quiet on homepages, feeds, search pages, or video tabs).

### Layer 4 — The Local Self-Learning Smart Engine (Pankti's Core USP)
The more you use and tinker with Pankti—picking areas, protecting quotes, running **✨ Survey**, or refining Site Profiles—the smarter Pankti's local engine becomes across the entire web:

- **What Teaches the Engine:**
  1. Saving areas in **Pick Areas** (*Text*, *Protect*, *Subtle Dim*, *Strong Dim*)
  2. Applying rules in **`✨ Survey Site Rules`** or **`✨ Survey Websites`**
  3. Editing **Picked Page Areas** in **Settings → Site Profiles**
  4. Importing Site Profiles from a backup (plus automatic one-time seeding from your existing customized Site Profiles)
  5. **Negative Feedback:** Turning Dimming OFF on a page lowers confidence in learned dim patterns that fired there—without ever adding a false positive vote.
- **All 6 Pattern Buckets Learned & Used:**
  1. **Main Text:** Improves article container detection and acts as a fallback if a website redesigns.
  2. **Subtle Dim:** Continuously sharpens out-of-the-box Subtle Dim clutter detection.
  3. **Strong Dim:** Recognizes proven heavy promo/banner clutter across sites.
  4. **Protected / Never-Dim:** Automatically shields blocks matching patterns you repeatedly protect (such as code, math, callouts, or quotes) from out-of-the-box Subtle Dim.
  5. **Article Markers:** Protects real articles from ever being skipped accidentally by automatic non-reading rules.
  6. **Non-Reading Paths:** Learns common homepage, search, tag, and archive paths to skip on unconfigured Auto-On sites.
- **Built-In Safety Guardrails:**
  - **5 Separate Page Types (Regimes):** Learns independently for *News / Magazine*, *Blog / Essay*, *Docs / Wiki*, *Forum / Thread*, and *General* sites so a forum pattern never misfires on a news article.
  - **Gibberish & Brittle-Rule Quarantine:** Automatically rejects random auto-generated website hashes, numeric IDs, old table layouts, and fragile deep chains so they never pollute the engine.
  - **Prose, Geometry & Cross-Page Sanity Checks:** Refuses to learn any dim rule that wraps wide article prose, refuses to learn text rules that only match short link menus, and refuses to learn article rules that also appear on skipped pages.
  - **Two-Speed Confidence Gate:** Safe helpers (*Subtle Dim* tie-breaking, *Never-Dim* shielding, and *Pick Areas* suggestions) activate early (`1+` clean site), while the 3 opt-in automatic toggles require **3+ independent clean sites with zero contradictions**—and are **OFF by default**.
  - **1 Vote Per Website + Recency Decay:** No single site can dominate the engine, and unused patterns gently fade after 45 days.
  - **Your Saved Site Profiles Always Win:** The Smart Engine only helps on unconfigured pages or after a redesign; it never overwrites your saved rules.

---

## 3. Glossary of Pankti Terms

| Term | Plain-English Meaning |
| :--- | :--- |
| **Line-Break Anchor** | Soft color applied to matching whole words at the end of one line and the start of the next line. |
| **Auto-On** | Automatically activates your chosen features (*Coloring*, *Subtle Dim*, *Strong Dim*) whenever you visit a saved website. Asks one-time browser permission for that domain only. |
| **Subtle Dim** | Softly fades secondary page clutter (`35%` opacity by default) and restores clarity on hover. Works out of the box. |
| **Strong Dim** | Strongly fades heavy distractions (`8%` opacity by default, down to `0%`). |
| **Protect** | Shields specific blocks (quotes, code, math, tables) from both coloring and dimming—even inside dimmed containers. |
| **Floating Button (Dual-Zone vs. Single-Zone)** | Optional on-page button. **Dual-Zone (default):** center **Icon** = Coloring, outer **Dimming Frame** = Dimming. **Single-Zone:** 1 click = Coloring, double-click = Dimming. Auto-hides in Pause, Snooze, and Fullscreen. |
| **Visual Profile** | A pure color palette (First Color, Second Color, Contrast). Built-in presets carry a `🔒` lock; editing colors automatically creates an editable custom copy. |
| **Site Profile** | Saved settings for **one website** (colors, reading style, picked areas, Site Rules, and up to 8 mirror domains of that exact same website). |
| **Mirror Domain** | Alternate or regional address for the *exact same website* (e.g., `bbc.com` and `bbc.co.uk`) inside one Site Profile. Use **Folders** and **Tags** to group *different* websites. |
| **Folder & Tag** | **Folders** group Site Profiles into collapsible sidebar categories (1 folder per site). **Tags** (`#longreads`, `#work`) are unlimited color-coded labels (up to 3 per site). |
| **Site Rules** | Strict 5-step filters telling **Auto-On** which pages are reading pages vs. non-reading pages. |
| **`! Issues` Health Check** | Detects when a website redesign breaks your saved rules, showing an amber `!` badge on the Floating Button, Popup, and Site Profiles tab. |
| **Page Polarity** | Detected background type on the active tab (`Light`, `Dark`, `Sepia`, `Tinted`, or `System`). |

---

## 4. Toolbar Popup (Quick Menu) — Top to Bottom

The popup maintains a **fixed height and consistent button positions**. When Pankti cannot run on a tab (internal browser page, paused everywhere, snoozed, or disabled site), a frosted overlay card explains why—with a 1-click action where available. Pressing `Esc` closes only open sub-views (like the color picker or `! Issues` panel) without closing the whole popup.

<p align="center"><img src="images/06-toolbar-popup.png" alt="Pankti Toolbar Popup" width="380"></p>

### Top Bar (Whole Browser)
| Control | What It Does |
| :--- | :--- |
| **Polarity Badge** (`Light` / `Dark` / `Sepia` / `Tinted`) | Shows the real background type Pankti detected on the active tab. |
| **`! Issues` Pill** *(only when broken rules are detected)* | Opens the zero-shift **Website Rule Issues** slide-over showing which saved rule stopped matching, with 1-click **Pick Areas**, **Re-Survey ↗**, or **Dismiss**. |
| **`⏸ Pause…`** (`15m`, `30m`, `1h`) | Temporarily pauses Pankti across *all* tabs and automatically resumes when the timer finishes. |
| **Master Switch** *(top-right)* | Turns Pankti ON or OFF across the entire browser without deleting any saved profiles. |

### Top Card (This Tab & This Website)
| Control | What It Does |
| :--- | :--- |
| **`Active on Tab`** | Turns line-break text coloring ON or OFF for the current tab right now. |
| **`Dim`** | Turns page dimming ON or OFF for the current tab. Applies automatic Subtle Dim to detected clutter if you haven't picked custom dim areas yet. |
| **`Re-apply`** | Re-scans the current tab and refreshes colors—useful after expanding collapsed comments or switching tabs inside a web app. |
| **`Snooze Site`** (`15 min`, `30 min`, `1 hour`) | Temporarily pauses Pankti on this website and auto-resumes. In Private Windows, snoozes apply only to that private tab in temporary session memory. |
| **`Auto-On`** + **`Grant Access`** | Automatically activates Pankti every time you visit this website (asks one-time permission for that domain). If permission was revoked, an inline **Grant Access** button appears right beside the switch. |
| **`Coloring` / `Subtle Dim` / `Strong Dim`** | Choose which features turn on automatically when **Auto-On** runs (e.g., auto-dim clutter without auto-coloring, or vice versa). Changing these immediately clears temporary tab overrides. |
| **`Pick Areas`** | Closes the popup and opens the 4-mode visual element picker directly on the webpage. |
| **`Site Rules ↗`** | Opens Settings directly to this website's **Site Rules & Loading** card, with a 1-click quick-approval banner to skip the current path or homepage. |
| **`Hide Button` / `Show Button`** | Hides or unhides only the on-page Floating Button on this website without disabling coloring or dimming. |
| **`Disable`** | Adds this website to **Disabled Sites** so Pankti ignores it completely until unblocked. |

### Bottom Card (Colors, Contrast & Optional Detailed Style)
| Control | What It Does |
| :--- | :--- |
| **`Site Profile` \| `Global Settings`** | Switch between editing **this website only** or your **Global defaults** for all websites without custom rules. |
| **Scope Bar** | Confirms which website you are editing; if mirror domains share this profile, offers 1-click **`Edit this site only`** to split it into its own Site Profile. |
| **`Light Pages` \| `Dark Pages`** | Selects which color slot you are viewing or customizing. |
| **`Visual Profile`** | Choose `Use Default (...)`, any locked built-in preset (`🔒`), or any custom palette. |
| **`Fresh`** | Samples the current webpage's exact background and text colors to generate a high-contrast custom palette tailored to that page. |
| **Color Swatches & `⇄ Swap`** | Click either swatch for a live spectrum color picker. Click **`⇄ Swap`** to flip which color appears first without duplicating any palette. |
| **`Contrast` (`50%–150%`)** | Below `100%` blends anchors more gently into body text; above `100%` boosts vividness and separation. |
| **Detailed Mode Extras** *(when `Popup Layout` = `Detailed`)* | Adds **Style**, **Pattern**, and **Edge Width** (`By Word Count` or `By Line %`) right inside the popup. |

### Footer
- **`Reset Visual Profile`:** Resets *only the currently selected Light or Dark palette slot* on this site back to Global Default (leaving your other slot, Swap, and picked areas untouched).
- **`Log`** *(visible only when Diagnostic Logging is ON)*: Copies the session diagnostic report to your clipboard (`Copied`).
- **`Backup`** *(visible when settings changed since last backup)*: Downloads a timestamped full backup in 1 click (or opens *Import / Export*, based on your setting).
- **`Settings`:** Opens the full 6-tab Pankti Settings page.

---

## 5. The On-Page Floating Button

The Floating Button gives you effortless on-page control without reaching up to the browser toolbar. It runs inside an isolated closed layer so webpages cannot read or interfere with it.

- **Default Visibility (`Auto-On`):** Shows automatically on your **Auto-On** websites *and* appears whenever you manually activate Pankti on any tab—requiring zero broad browser permissions.
- **Automatic Hiding:** Automatically hides during **Global Pause**, **Site Snooze**, and whenever any video, presentation, or element enters **Fullscreen**—reappearing cleanly as soon as you exit.
- **Three Interaction Modes (configurable in Settings → Advanced → Page Dimming & Frame):**
  1. **`Dual-Zone (Icon + Frame)` *(Default)*:** Clicking the center **Icon** toggles text coloring instantly. Clicking the outer frosted **Dimming Frame** toggles page dimming instantly (when dimming turns ON, the outer frame clears away so it never distracts you).
  2. **`Single-Zone (Double-Click)`:** One compact button—single-click toggles coloring; double-click toggles dimming.
  3. **`Menu & Shortcut Only`:** Single-click toggles coloring immediately; dimming is controlled from the right-click menu, popup, or keyboard shortcut.
- **Right-Click (or Long-Press) Quick Menu:** Includes **Re-apply Colors**, **Toggle Dimming**, **Toggle Auto-On**, **Pick Areas**, **Snooze** (`15m`, `30m`, `1h`), **Hide Button Here**, **Disable Site**, and **Settings**.
- **Rule Health Badge (`!`):** When a website redesign breaks your saved rules, a subtle amber `!` badge appears on the inward-facing corner of the button. Clicking it opens a screen-safe card with **Re-pick Areas**, **Review Site Rules**, and **Dismiss (14 days)**.
- **Moving & Locking:** Drag the button anywhere on screen (when unlocked), or use **Set Position** in Settings for drag-placement mode. Resizing your window automatically keeps the button and its menus safely inside the screen.

---

## 6. Visual Page Tools: Pick Areas & Site Rule Element Picker

To keep normal browsing ultra-lightweight, Pankti loads its visual pickers **on demand** only when you click **Pick Areas** or **Pick on Tab…**.

### A. `Pick Areas` (4 Color-Coded Modes)
1. **Text (`Blue`):** Marks which article/content containers Pankti should color. Supports single-click and drag-box selection across multiple paragraphs.
2. **Protect (`Green`):** Marks blocks inside an article (pull-quotes, tables, math, code boxes) that Pankti must **never color and never dim**—even if an outer container is dimmed. Also teaches the Smart Engine's `Never-Dim` bucket.
3. **Subtle Dim (`Amber`):** Marks secondary clutter (navigation menus, sidebars, related links, comment sections) to soften gently and brighten back to `100%` on hover. On unconfigured pages, Pankti pre-highlights detected page clutter live so you can click `×` to keep anything you want—or press `Esc` immediately to cancel without saving.
4. **Strong Dim (`Red`):** Marks heavy distractions (sticky promos, newsletter pop-ins, clutter bars) to fade strongly.

**Every Picker Control Explained:**
- **Smart Auto-Generalize:** Click a second similar item (like two sidebar cards) and Pankti automatically generalizes the rule to match sibling cards.
- **`↑ Parent` / `↓ Child` (or `Alt + Mouse Wheel`):** Steps up to a larger outer container or down to a tighter inner element.
- **`− Narrower` / `+ Broader`:** Tightens or widens how many matching blocks on the page are included, with a live **`Matches N`** badge.
- **`Suggest Clutter` *(in Subtle/Strong Dim modes)*:** Highlights detected non-article clutter (menus, headers, sidebars, footers, promos) in 1 click.
- **`Preview Clean`:** Temporarily hides colored selection outlines so you can inspect the exact live reading and dimming result before finishing.
- **`×` Badges & `Clear Tab`:** Click `×` on any highlighted block (or chip) to remove a single rule, or click `Clear Tab` to clear the current mode. Changes auto-save as you refine; press **`Done (Esc)`** when finished.

![Choose what fades away — Pick Areas Subtle & Strong Dim](images/04-pick-areas-dimming.jpg)

![You decide what gets colour — Pick Areas Text selection](images/05-pick-areas-text.jpg)

### B. `Site Rule Element Picker` (`Must Have` / `Skip If Found`)
Launched from **Settings → Site Profiles → Site Rules & Loading → Pick on Tab…**:
- Switch between **`Must Have (Reading Page)`** (an element that *only* appears on articles, like an author byline or article body) and **`Skip If Found`** (an element that *only* appears on non-reading pages, like a front-page hero grid).
- Includes a drag handle (`⋮⋮`), `⇅ Top` (flips the bar to the top of the screen), `↑ Parent`, `↓ Child`, and **live cross-tab verification** against other open tabs of that website so you immediately see if an element accidentally appears on pages it shouldn't.

---

## 7. Full Settings Page Reference (All 6 Tabs, In Exact Order)

### Top Bar (Always Visible)
- **Brand & Version:** Shows `Pankti v1.1.12` and Pankti's tagline.
- **`UI Theme (Light → Dark)`:** *System Auto* or **24 handcrafted themes** ordered from brightest paper (*Makrana*, *Kora Silk*, *Khadi*) to deepest dark (*Deccan Basalt*, *Warli Earth*, *Kanjeevaram Plum*)—all verified for WCAG AA high-contrast readability.
- **`Motifs`:** Toggles subtle decorative margin motifs on Settings and the Popup.
- **`⏸ Pause…` & `Active` Master Switch:** Same browser-wide pause controls as the Popup.
- **`Backup needed` pill:** Appears after settings edits until you click it to back up or click `×` to dismiss.

### 7.1 Quick Guide Tab
- **3-Step Visual Strip:** *1. Instant Line-Break Anchors · 2. Focus Dimming & Pick Areas · 3. Self-Learning Engine & Site Rules*.
- **Try It Live Right Here:** Interactive sandbox where you can toggle **Anchors: ON/OFF**, toggle **Dim: OFF/ON** on a mock sidebar (hover the dimmed sidebar to test hover-restore), switch between *Light*, *Sepia*, and *Dark* paper, and test **Style** and **Pattern** live.

---

### 7.2 Settings Tab (Basic & Advanced)

![Pankti Settings Tab — Controls, Style, Advanced Settings & Smart Engine](images/07-settings.png)

#### Basic Card 1 — `⚙️ Controls & Activation`
| Setting | Default | What It Does |
| :--- | :--- | :--- |
| **Toolbar Click** | `Quick Menu` | **Quick Menu** opens the popup on left-click. **Direct Toggle** switches Pankti immediately on left-click (right-click still opens all actions). |
| **Direct Click Toggles** *(Direct Toggle only)* | `Current Tab Only` | Chooses whether a left-click toggles *Current Tab Only*, *Current Website (Auto-On)*, or *Whole Browser (Master Switch)*. |
| **Floating Button** (`Customize ▾`) | `Auto-On` | **Off:** hidden unless overridden per site. **Auto-On:** appears on Auto-On sites and any tab you activate manually. **Saved:** appears on all saved Site Profiles. **All:** appears everywhere (asks broad site permission once). Click **Customize ▾** to jump straight to Floating Button styling. |
| **Coloring & Dimming Shortcuts** | `Not set` | Optional keyboard shortcuts (unassigned by default so Pankti never hijacks browser keys). Click **`Manage in Browser ↗`** to bind them; shortcut badges refresh automatically when you return. |

#### Basic Card 2 — `🎨 Default Reading Colors & Popup` (`Edit Palettes →`)
| Setting | Default | What It Does |
| :--- | :--- | :--- |
| **Light Pages** (with live `● ●` dots) | `Classic Light` | Default Visual Profile used on light-background websites. Live color dots preview your active anchor colors at a glance. |
| **Dark Pages** (with live `● ●` dots) | `Balanced Dark` | Default Visual Profile used on dark-background websites. |
| **Light / Dark Detection** | `Page Background` | **Page Background (Recommended)** inspects each webpage's real rendered colors (including Sepia and Tinted pages). **Browser / Device Theme** follows your OS light/dark mode. |
| **Popup Layout** | `Compact (Default)` | **Compact** shows activation, colors, and contrast. **Detailed** appends Style, Pattern, and Edge Width inside the popup. |

#### Basic Card 3 — `📖 Reading Style & Edge Width`
| Setting | Default | What It Does |
| :--- | :--- | :--- |
| **Coloring Style** | `Whole-Word Gradient` | **Solid Anchor:** flat color on edge words. **Whole-Word Gradient:** steps smoothly word-by-word toward body text. **Character Gradient:** continuous per-letter fade. |
| **Anchor Pattern** | `Alternating (every 2nd break)` | **Alternating:** 2 colors, every 2nd line break (calmest). **Minimal:** 1 color, every 2nd break. **Continuous:** 2 colors, every single line break. |
| **Edge Width Mode** | `By Word Count` | **By Word Count** tints `1–5` whole words per side. **By Line Percentage** tints `5%–50%` of each line's width. |
| **Words per side / Line % per side** | `2 words` / `20%` | Controls how far the color cue reaches into each line. |
| **Skip right-edge anchor on final line** | `ON` | Leaves the end of a paragraph's last line uncolored since there is no next line to jump to. |
| **Short-word boost** *(Word Count mode)* | `ON (≤ 3 chars)` | Adds `+1` extra word when the edge word is short (like `a`, `in`, or `the`, configurable `1–6` chars) so the cue stays easy to spot. |
| **Clean break** *(Line % mode)* | `ON` | Rounds the colored zone to whole word boundaries instead of cutting mid-word. |

#### Advanced Card A — `Floating Button` (`Set Position`)
| Setting | Default | What It Does |
| :--- | :--- | :--- |
| **Button Size** | `36 px` (`24–52 px`) | Width and height of the Floating Button. |
| **Icon Opacity** | `65%` (`15%–80%`) | Opacity of the center Pankti lines (automatically boosts subtly when Dimming is ON). |
| **Border & Frame Strength** | `65%` (`30%–100%`) | Glass opacity of the button's border and outer Dimming Frame (clears away while Dimming is ON). |
| **Horizontal / Vertical Margin** | `Right 20 px`, `Bottom 24 px` | Screen corner (`Left`/`Right` & `Top`/`Bottom`) and pixel distance (`0–600 px`). Click **`Set Position`** to drag it visually. |
| **Lock button** | `ON` | Prevents accidental dragging on websites (still movable anytime via *Set Position*). |
| **Hover tooltip** | `ON` | Shows a clean action hint when resting your mouse over the Floating Button. |
| **Preview here** | `ON` | Displays a live sample of the Floating Button on the Settings page. |

#### Advanced Card B — `Page Dimming & Frame` (`Preview: Dim OFF`)
| Setting | Default | What It Does |
| :--- | :--- | :--- |
| **Dimming Mode** | `Dual-Zone (Icon + Frame)` | **Dual-Zone:** Icon = Coloring, outer Frame = Dimming. **Single-Zone (Double-Click):** 1 click = Coloring, double-click = Dimming. **Menu & Shortcut Only:** right-click menu or shortcut. |
| **Double-Click Delay** *(Single-Zone)* | `280 ms` (`150–500 ms`) | Wait window to distinguish a double-click from a single click. |
| **Frame Size / Frame Tint** *(Dual-Zone)* | `12 px`, `Neutral Glass` | Thickness (`8–20 px`) and tint (*Neutral Glass*, *Warm Tint*, *Cool Tint*) of the clickable outer Dimming Frame. |
| **Subtle Dim Default** | `35%`, `Restore on hover: ON` | Global default opacity (`5%–95%`) and hover-restore for Subtle Dim. |
| **Strong Dim Default** | `8%`, `Restore on hover: OFF` | Global default opacity (`0%–95%`) and hover-restore for Strong Dim. |

#### Advanced Card C — `Reading Behavior & Loading`
| Setting | Default | What It Does |
| :--- | :--- | :--- |
| **When to Apply on Auto-On** (+ **Delay**) | `Recommended — after page settles` (`800 ms`) | **Fastest:** before web fonts load. **After fonts & images:** waits for full load. **Recommended:** waits for dynamic layouts to settle. **Fixed time delay:** waits your chosen milliseconds after load. |
| **Default Text Selectors** | `p, li, blockquote, dd` | Default page elements scanned for body text on unconfigured websites. |
| **Right-Edge Anchor Width** | `Match Left Edge` | **Minimal** trims the departing line-end cue to 1 word (`+1` if short) while keeping full width at the start of the next line. Automatically applies to the **left edge** in right-to-left languages (Arabic, Hebrew, Urdu). |
| **Hyperlink Protection** | `Off (Color normally)` | **Preserve underline on links** keeps link underlines crisp across all styles (including Character Gradient); **Skip hyperlinks** leaves clickable links uncolored. |
| **Live Watch (infinite scroll)** | `OFF` | Incrementally colors newly loaded paragraphs as you scroll. Keep OFF globally to save battery; turn ON per site for infinite feeds. |
| **Include embedded frames (iframes)** | `OFF` | Keep OFF globally so ad/video/widget frames stay untouched; override per site when needed. |

#### Advanced Card D — `Contrast, Privacy & Diagnostics`
| Setting | Default | What It Does |
| :--- | :--- | :--- |
| **Auto-adjust contrast on colored pages** | `ON` | Automatically adapts clashing anchor hues and preserves legibility on tinted or colored paper. |
| **Allow saving site settings in Private Windows** | `OFF` | Keeps private browsing completely out of local storage and backups. |
| **Allow anonymous Smart Engine learning in Private Windows** | `OFF` | Strictly OFF by default. When ON (with Private Window saving), records only anonymous layout patterns—never URLs or history. |
| **Show backup reminder pill** (`Import / Export →`) | `ON` | Shows the subtle *Backup needed* pill in Settings and the Popup after changes. |
| **Diagnostic log** (`Copy Report`, `Download Log`, `Clear`) | `OFF` | Stores up to 200 timing/decision events in temporary session memory only (website domains only, never full URLs, never Private Windows, wiped when browser closes). **Copy Report** and **Download Log** are always available to export the report + anonymous Smart Engine snapshot. |

#### Advanced Card E — `🧠 Smart Engine (Self-Learning)`
| Control | Default | What It Does |
| :--- | :--- | :--- |
| **Readiness Badge** | `Learning (0 / 5 sites — playing safe)` | Tracks trained websites until **`Engine Ready ✓`** (auto-seeds from your existing customized Site Profiles). |
| **`✨ Survey Websites…`** | — | Opens the unified multi-site Survey window to train the engine across multiple open tabs at once. |
| **`Export Engine Data`** | — | Downloads your anonymous Smart Engine pattern snapshot (zero URLs or page text). |
| **`Reset`** | *(greyed out at 0)* | Clears locally learned Smart Engine patterns without touching any saved Site Profiles, Folders, Tags, or Palettes. |
| **Auto-apply learned Strong Dim clutter** | `OFF` | Auto-applies Strong Dim to untouched heavy promo clutter proven across 3+ clean sites. Never overrides custom picks. |
| **Auto-skip learned non-reading pages** | `OFF` | Auto-skips proven non-reading paths on Auto-On sites without custom Site Rules (while checking proven Article Markers so real articles are never skipped). |
| **Use learned article containers fallback** | `OFF` | Uses proven article container patterns when standard detection can't find the main article or after a website redesign. |

---

### 7.3 Visual Profiles Tab (Color Palettes)

![Pankti Visual Profiles Tab — Color Palettes & Live 17-Language Preview](images/08-visual-profiles.png)

- **Top Toolbar:** Search palettes, multi-select **`Filter ▾`** (combine *Built-in*, *Custom*, *Used by Sites*, *Unused Custom* with 1-click **Clear**), Sort (*Default*, *Custom First*, *A–Z*, *Most Used*), **`Auto-delete on Revert`**, **`Clean Unused (N)`** (opens searchable modal; greyed out at `0`), **`Select`** (bulk delete custom palettes), and **`+ New Profile`**.
- **Built-in Presets (`🔒`):** Stay locked for safety. Clicking **`⇄ Swap`** flips primary color even on locked presets; editing colors or contrast automatically saves an editable custom copy (max `32` chars).
- **Linked Site Profiles Popover:** When a palette is used by multiple websites, clicking `+N more` opens a searchable popover—click any **`Site: Name ↗`** item to jump straight to that website in **Site Profiles**.
- **17-Language Live Preview & Generator:** Test any palette across 17 scripts (English, Mandarin Chinese, Hindi, Spanish, Arabic RTL, Urdu RTL, Japanese, Korean, French, German, Russian, etc.) on *White*, *Sepia*, *Dark Slate*, *OLED Black*, or *Custom BG/Text*—and use **`Generate…`** to create 1–3 balanced palettes for any background color.

---

### 7.4 Site Profiles Tab (Websites, Folders, Tags & Overrides)

- **Top Toolbar:**
  - **`+ Folder`:** Create 1-level collapsible Folders (max `24` chars, 12 colors).
  - **`Manage Tags`:** Create unlimited global tags (`16`-char max, 12 colors), search tags, rename, recolor, delete, or click **`Assign Sites…`** to check/uncheck websites in a searchable list.
  - **`✨ Survey Websites…`:** Opens the unified 2-column Survey modal showing **all** open browser tabs (with live Search, multi-select **`All Websites ▾`** filter, **`Active tabs only`** to hide sleeping tabs, **`Current window only`**, **`Select All` / `Clear`**, plus pasted links scanned in safe background batches that never close your own tabs).
  - **`! Issues (N)`** *(appears when issues exist)*: Opens the **Issues Hub** filter bar (*All Issues*, *Broken Rules / Areas*, *Missing Site Access*, *Hidden Floating Button*).
  - **`Select`:** Bulk mode (`Shift+Click` for range selection) → **Move to Folder…**, searchable multi-tag **`Tags…`** popover, **Auto-On…** (single browser permission prompt), **Domains…** (pause/resume), **Reset to Global…** (by section, keeping picked areas), or **Delete**.
  - **`+ New Site`:** Address-first creation (enter the website address, auto-derives a clean site name).
- **Left Sidebar:**
  - Switch between **`Folders`** (with collapsible **Unfiled** and folder `⋯` actions; deleting a folder moves its sites safely to *Unfiled* by default unless you explicitly check *Also permanently delete*) and **`Flat List`**.
  - Sort (*Newest*, *Edited*, *A → Z*, *Auto-On*), Search (matches folders, names, domains, `#tags`), multi-select **`Status ▾`** (combine **Open Tabs Only**, *Auto-On*, *Has Site Rules*, *Has Dimming*, *Custom Colors*, *Has Mirrors*, *Has Paused*), multi-select **`Tags ▾`**, and 1-click **`× Reset Filters`** whenever any filter is active.
- **Right Editor:**
  - **Sticky `Keep expanded:` Bar:** Choose which detail cards stay open as you click between websites (remembered locally across sessions).
  - **Essentials Card:** Website Name (`40` chars), Folder, Tags (up to 3), **Website & Mirror Domains** (`+ Mirror`, max 8; click any chip to *Pause/Resume*, *Split into Own Site Profile*, or *Remove Mirror Rule*—the last two are greyed out when a site has only 1 domain), **Auto-On** + checkboxes, Light & Dark Palettes, Primary Color, Light/Dark Detection (*Inherit*, *Page Background*, *Browser Theme*), and **Reset Overrides to Global** (keeps Folder, Domains, Tags, and Picked Page Areas).
  - **4 Collapsible Override Cards** *(each shows an amber `Custom (N)` badge + safe section Reset)*:
    1. **Reading Style & Edge Width**
    2. **Site Rules & Loading:** Ordered in exact 5-step evaluation priority (**1. Skip URL Paths → 2. Allow URL Paths → 3. Skip If Found → 4. Must Have → 5. Reading Pages Only**), plus **Live Open-Tabs Inspector** (`↻ Inspect Open Tabs` shows live paragraph/word counts and `Runs ✓` / `Skipped` badges), **`✨ Survey Site Rules…`**, **`Pick on Tab…`**, and per-site Loading/RTL/Link/Iframe/Live Watch overrides.
    3. **Picked Page Areas & Dimming:** Edit *Text*, *Protected*, *Subtle Dim*, and *Strong Dim* rules in place (saving also teaches the Smart Engine!), launch **Pick Areas on Open Tab…**, and override Subtle/Strong Dim opacity & hover-restore.
    4. **Floating Button:** Alerts with 1-click **`Unhide`** if blocked via the Floating Button Blocklist, and overrides visibility, size, opacity, and screen corner (`Left`/`Right` & `Top`/`Bottom`).

---

### 7.5 Blocklist Tab
Two separate, searchable, sortable, pausable lists—each showing **`X active · Y paused`** counts, **Wildcard Overlap warnings**, and **Bulk paste**:
1. **Floating Button Blocklist:** Hides *only* the on-page Floating Button on matching domains or paths (e.g., `example.com`, `*.example.org/docs/*`).
2. **Disabled Sites:** Completely turns off Pankti on matching domains or paths. Click **`⏸ Pause`** / **`▶ Resume`** anytime without losing your rule.

---

### 7.6 Import / Export Tab
1. **💾 Full Backup & Restore:**
   - Displays a live count summary (`📁 Folders · 🌐 Sites · 🎨 Custom Palettes · 🚫 Blocklist Rules`).
   - **`⬇ Full Backup`:** Downloads everything into one timestamped `pankti-backup-YYYY-MM-DD_HH-MM.json` file.
   - **`⬆ Choose JSON File…` (Import Preview):** Searchable preview with separate checkboxes for **Global Settings**, **Folders**, and **Blocklists** (*Merge* or *Replace*), plus duplicate handling:
     - *Keep Both (Rename Copy)*: Keeps existing items and imports duplicates as `Name (2)`.
     - *Overwrite Existing (Keep Links)*: Updates matching palettes and sites in place without breaking palette links.
     - *Skip Existing*: Imports only brand-new items.
   - **Popup "Backup" Button Action:** Choose *Fast 1-click full backup (Default)* or *Open this Import / Export tab*.
2. **📤 Export Specific Profiles:** Bidirectional sharing—export Site Profiles with `[✓] Auto-include linked custom Visual Profiles`, or export Visual Profiles with `[ ] Also include Site Profiles using selected palette(s)`.
3. **Factory Reset:** Resets Pankti cleanly back to fresh-install defaults (with confirmation).

---

## 8. Step-by-Step "How Do I…?" Playbooks

### 1. Make a news site activate ONLY on articles (never the homepage or video hub)
1. Open 2 articles and the homepage of that news site in normal tabs.
2. Flip **Auto-On** ON in the Popup, then click **`Site Rules ↗`**.
3. Click **`✨ Survey Site Rules…`** → mark the articles **`✓ Run Here`** and the homepage **`✗ Skip Here`** → click **Apply Selected Rule(s)**.

### 2. Dim a messy site without hiding quotes, code, or tables inside the article
1. Click **Pick Areas** in the Popup (or right-click the Floating Button).
2. Use **Subtle Dim** (`Amber`) or **Strong Dim** (`Red`) to fade clutter.
3. Switch to **Protect** (`Green`) and click any quote, math, table, or code block you want kept bright—it stays bright even inside dimmed containers and teaches the Smart Engine's `Never-Dim` bucket.

### 3. Train the Smart Engine in 3 minutes
1. Open 5–6 websites you regularly read (a mix of news, blogs, docs, or forums—ideally 2 articles + 1 homepage per site).
2. Open **Settings → Site Profiles → `✨ Survey Websites…`**.
3. Use Search, **`All Websites ▾`** (multi-select), and **`Active tabs only`** to pick your live tabs, mark reading vs. non-reading pages, and apply.
4. Check **Settings → Advanced Settings → 🧠 Smart Engine**: once it shows **`Engine Ready ✓`**, optionally enable any of the 3 automatic smart toggles!

### 4. Fix a website after it redesigns and breaks your rules
1. When you see the subtle amber **`!`** badge on the Floating Button, Popup (**`! Issues`**), or Site Profiles (**`! Issues (N)`**), click it to see which rule missed.
2. Click **Pick Areas** (or **Re-Survey ↗**) to update the broken rule in 10 seconds—or click **Dismiss** if it was just a special one-off layout.

### 5. Organize 50+ websites cleanly
- Create 4–6 **Folders** (*News*, *Tech Docs*, *Blogs*, *Reference*) and a few color-coded **Tags** (`#daily`, `#longreads`, `#work`).
- Use **`Select`** mode (`Shift+Click` for ranges) to move folders or bulk-tag in 1 click.
- Use **`Status ▾` → Open Tabs Only** whenever you want to jump straight to the websites you currently have open.

### 6. Split a mirror domain into its own separate Site Profile
- In **Site Profiles**, click the domain chip you want to separate (e.g., `cooking.nytimes.com`) and click **`Split into Own Site Profile`**—or click **`Edit this site only`** right inside the Popup's Scope Bar.

### 7. Enable infinite-scroll coloring without draining battery
- Leave **Live Watch** OFF globally in **Settings → Advanced → Reading Behavior & Loading**.
- Open **Site Profiles** → select only the specific infinite-scroll website → expand **Site Rules & Loading** → turn **Live Watch** ON for that website alone.

### 8. Back up and move Pankti to another browser
1. Go to **Settings → Import / Export → `⬇ Full Backup`**.
2. In the new browser, install Pankti → **Import / Export → `⬆ Choose JSON File…`** → pick your backup → **Import Selected**.
3. Click **Grant Site Access** in the top banner once to authorize your **Auto-On** sites in the new browser.

---

## 9. Getting the Optimum Use Out of Pankti

### Recommended Setups by Reading Style
- **Casual Reader (Zero Setup):** Keep defaults (*Quick Menu*, *Dual-Zone* Floating Button, *Auto-On* visibility). Click the toolbar icon on any long article, click the outer Dimming Frame to fade clutter, and flip **Auto-On** for your top 5 sites.
- **Heavy News & Research Reader:** Organize sites into Folders + Tags, run **`✨ Survey Websites…`** across your top 6–8 sites so **Smart Engine** reaches `Engine Ready ✓`, enable **Auto-skip learned non-reading pages** and **Article container fallback**, and use **`Status ▾` → Open Tabs Only** in Site Profiles.
- **Minimalist / Dimming-Only Reader:** Turn **Auto-On** ON for favorite sites, uncheck **Coloring**, and keep **Subtle Dim** (and **Strong Dim**) checked—Pankti quietly fades distractions while leaving article text completely untouched.

### Pro Tips
- **Use `Fresh` on colored/sepia blogs:** Generates a custom palette mathematically tuned to that exact paper tint in 1 click.
- **Use `Protect` generously:** Every quote, table, or code box you protect stays bright inside dimmed areas *and* trains your local Smart Engine to protect similar blocks everywhere.
- **Keep `Live Watch` and `Embedded frames` OFF globally:** Only turn them on for individual sites that truly need them.
- **Keep `Keep expanded:` tailored:** Check only the 1–2 override cards you edit most in Site Profiles so switching between websites stays fast and uncluttered.

---

## 10. Privacy, Permissions & Troubleshooting FAQ

- **Why did my browser ask for permission when I turned on Auto-On?**  
  Pankti never requests access to all websites on install. Enabling **Auto-On** asks permission for *that specific website only* once.
- **Why won't Pankti run on `about:config`, `chrome://extensions`, or add-on stores?**  
  All browsers block extensions from running on internal browser pages and official add-on stores for security.
- **Why isn't my Floating Button showing on a website?**  
  Check if: (1) Pankti is **Paused**, the site is **Snoozed**, or you're in **Fullscreen** (it auto-hides during all three), (2) the Popup shows **`Show Button`** (click it to unhide), or (3) **Site Profiles → Floating Button** shows a Blocklist conflict banner with 1-click **`Unhide`**.
- **Does Pankti affect printing or "Save as PDF"?**  
  No—Pankti wraps highlights in screen-only styles, so printed pages and PDFs stay clean native ink.
- **What does the Smart Engine store? Can I clear it?**  
  Only anonymous layout patterns and one-way domain hashes—never URLs, page titles, or reading history, and never included in regular JSON backups. You can inspect or clear it anytime in **Settings → Advanced Settings → 🧠 Smart Engine → Export Engine Data / Reset**.
- **Found a bug or have an idea?**  
  Open an issue anytime at **[https://github.com/erased6133/pankti/issues](https://github.com/erased6133/pankti/issues)**.

---

*Pankti v1.1.12 — All Rights Reserved.*
