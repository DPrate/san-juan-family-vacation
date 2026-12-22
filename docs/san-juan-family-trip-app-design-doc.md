# San Juan Family Trip Companion App — Living Design Document (v1.2)

**Trip:** Prate Family Vacation · Caribe Hilton, San Juan, PR (`Jan 30 – Feb 4, 2027`, 5 nights)\
**Travelers (5):** Daniel, Jessica, Brooklyn (22), Colton (19), Athena (16)\
**Builders:** Daniel & Colton (Cursor Pro + Git/Sourcetree)\
**Source Baseline:** `data/trip-plan-baseline.json` (exported from `v16` deck, `$6,000` Cash Budget)

---

## 1. Purpose & Core Vibe

A lightweight, mobile-friendly companion web app that turns our trip planning deck into a **live family hub**. It balances two goals:

1. **Real Budget & Coordination Tool:** Keeps track of our `$6,000` Cash Budget, receipt splits, packing lists, daily plans, and check-ins.
2. **Game-Jam Fun:** Gives everyone a reason to actually open the app every day—customizable avatars, a sports-network ticker, celebration animations, and an Arcade tab with high-score bragging rights (and wearable championship belts!).

---

## 2. Engineering Stack & Architecture Rules

* **Runtime:** Vanilla ES6+ JavaScript (native ES Modules), semantic HTML5, modern CSS3 (Flexbox/Grid, CSS custom properties), HTML5 Canvas 2D for Arcade games/avatars.
* **No Build Tax:** Zero npm packages, zero bundlers (no React, Vue, Vite, Webpack, Babel). Runs directly via **Live Server** in Cursor.
* **Headless Separation:**
  * `engines/` — Pure, deterministic domain logic (budget math, dinner calculator, receipt splitting, game physics, state reducers). **No `document`, `window`, or DOM mutations.**
  * `views/` — Thin DOM controllers, rendering, Canvas loops, modals, drag/drop.
  * `services/` — Clean adapter interfaces for `localStorage`, JSON import/export, optional cloud sync/auth, and geolocation.
* **Single Source of Truth (SSOT):** Config constants (budget caps, travelers, restaurant prices, room confirmations, theme colors) live in one central `config.js`.
* **QA & Parity Gate:** In-browser test harness (`test.html`) with native assertions. Any rule/enum change updates matching engines, templates, and tests in the same commit.
* **Plain-English ("KISS") Copy Rule:** No corporate jargon. A 16-year-old band kid and a 39-year-old executive should both read every label effortlessly (e.g., *Travel Costs* instead of *Transit*, *Cash Budget* instead of *OOP Target*).

---

## 3. Baseline Trip Data (Seeded from v16 Snapshot)

* **Rooms (Points, \$0 Cash):**
  * Room 1 (`#3144155702`, 1 King): Daniel & Jessica (`300,000 pts`, 5th Night Free).
  * Room 2 (`#3138387551`, 2 Doubles): Brooklyn (added), Colton, Athena (`300,000 pts`, 5th Night Free).
  * Old Cash Backup Canceled: `#1587486876` (for `#3144938383`).
* **Flights:** AA `SEEHBW` (`$1,577.50` total, ORD ↔ SJU) + `$120` Chicago airport drive/park baseline.
* **Master Cash Budget:** `$6,000` (editable by Admin: Daniel & Jessica).
* **Current v16 Snapshot Choices:**
  * Snorkeling: `both` (Guided + DIY)
  * Old San Juan: `diy`
  * El Yunque: `standard`
  * Girls' Spa: `direct`
  * Boys' Track: `mixology` (Casa BACARDÍ)
  * Bio Bay: `self`
  * Dinner: `vianda` (2 apps, 3 drinks/adult, 2 mocktails, standard entrees, 2 desserts, 20% tip, Resy `-$100` ON)
  * Travel Costs: `uber` (`$75`/day rental reference, `self` parking)
* **Group Limit (Soft Cap):** `$2,000` (flags overages live).
* **Kids' Choice A Savings:** `+$100` each for Brooklyn, Colton, Athena.

---

## 4. Core Features (Must-Haves — v1 & v1.5)

### 4.1 Three-State Budget Meter & "Normal Cash-Money"

1. **Green — Under Budget:** Remaining share + daily amount (`$/day`) + live **"Back to Normal Life Cash-Money"** payout (`50¢` per unspent dollar).
2. **Amber — Savings Shield:** Base share is `$0`; personal piggy bank is covering extra spend.
3. **Red — IOU Territory:** Piggy bank empty; logs exact debt owed to Mom & Dad on Personal Hub + Admin view.

### 4.2 Personal Piggy Banks & Public Gift Celebrations

* Savings stay **per-person by default**.
* Optional one-step confirmation modal to donate piggy-bank funds to the Family Pool, firing a **Twitch-style falling-money animation** + Global Ticker shoutout.

### 4.3 Receipt Tracking, Splitting & Admin Review Queue

* 3 split modes: **Equal**, **By Person / %** (auto-balanced remainder), and **Itemized**.
* Mocked/local receipt parser first (`ocr` vs. `manual_override`), then optional Vision/OCR adapter.
* Duplicate alert queue for **Daniel & Jessica** (*Merge* vs. *Keep Separate*).

### 4.4 Plan Portability (JSON Sync)

* Export/import compatible with `data/trip-plan-baseline.json`. Importing updates live state; **Reset to Default** restores baseline.

### 4.5 Interactive Dinner & Travel Cost Calculators

* Vianda default vs. Casita Miramar; No-Rental (UberXL/X) vs. 2-Day vs. 5-Night Rental + parking.

### 4.6 Base Packing List + Shareable Clones

* Editable/deletable defaults + **Restore Default Items** + 3 import modes (*Overwrite*, *Merge New Only*, *Manual Cherry-Pick*).

---

## 5. Social, Avatars & Dual-Scope Ticker (v2)

* **4-Layer Paper-Doll Avatar System:** Cute human/animal base, personal look, scene/gear override (beach, snorkel, explorer hat, spa robe, rum barrels, disco, Arcade Championship Belt), rendered across Customizer, Hub, Overview, Map, and Arcade.
* **Family Overview:** Portrait awareness with **`Per Plan`** vs. **`Checked in Xm ago`** pills and one-tap **Switch Vibe / Check In**.
* **Dual-Scope Sports Ticker:** Global Family Feed (countdowns, gifts, high scores) + Personal Feed (reminders, private IOU nudges).

---

## 6. Browser-Based "Snap Map" Location Tracker (v2.5)

* Updates on app open + manual **Update My Pin** button (no native wrapper).
* **Freshness Badges** required on every pin (`Live · 2m ago` vs. `Last seen 3h ago · Per Plan`).
* Optional background safety net: Google Maps Location Sharing or Life360 free tier.

---

## 7. The Arcade Tab ("Game Room")

* Shared high-score leaderboard, Global Ticker alerts, and equip-able **Championship Belts** for #1 players.
* Lineup: **Turtle Dodge** (top priority), **Fort Runner**, **Island Memory Match**, **Piña Colada Stacker**, **Bio Bay Pop**, and **Puerto Rico & Prate Family Trivia**.

---

## 8. Weekend Milestone Roadmap

* **Milestone 1:** Local-first v1 + `test.html` engines.
* **Milestone 2:** v1.5 email magic-link auth + shared persistence + Admin queue.
* **Milestone 3:** v2 dual-scope ticker, celebrations, check-in pills, chat, **Arcade + Turtle Dodge**.
* **Milestone 4:** v2.5 4-layer avatars, Championship Belts, **Snap Map**, and extra Arcade games.

---

## 9. Commit Message Standard (Designer & Cursor Handoff)

Whenever Gemini (as designer) or Cursor drafts a commit message for this repository, follow this exact structure so history stays consistent across chats:

```text
<type>: <short summary>

### Summary
<1–2 sentences explaining why this change exists and what it affects.>

### Changes
* **<Area> (`<path>`):** <What and changed why.>
```

* Allowed types: feat:, fix:, chore:, docs:, refactor:, test:, style:
* Optional sections: ### Contents (for initial/snapshot imports) or ### Notes / Follow-ups
* Privacy guardrail: Never include confirmation numbers, credentials, payment details, or API keys in commit messages.