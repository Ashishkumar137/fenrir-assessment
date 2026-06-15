# WEB-001: RaidShare Pro - Loot Settlement & Squad Treasury Manager


## Context

BlackVault Gaming Collective manages organised raid groups for extraction‑based multiplayer games. Raid leaders currently spend significant time manually calculating loot splits, carry fees, and tips after each session. The organisation requires a web‑based utility that automates raid settlement calculations, improves transparency, and reduces disputes among team members.

This project delivers a **pure front‑end web application** - no backend, no user accounts, no real‑time sync. The tool will be used by raid leaders on desktop and mobile browsers.

---

## Project Information

| Field | Details |
|-------|---------|
| Project ID | WEB-001 |
| Category | Web Development |
| Project Type | Loot Settlement & Treasury Manager |
| Client / Brand | BlackVault Gaming Collective |
| Platform / Medium | Web browser (desktop, tablet, mobile) |
| Deliverable Type | HTML/CSS/JS static files |
| Primary Goal | Provide a self‑contained settlement calculator that stores session history in localStorage. |

---

## Main Goal

Build a single‑page web application that allows a raid leader to create a session, add squad members, assign contribution weights, enter loot items (with value lookup), apply a carry fee, allocate tips, and instantly see final player shares. The tool must export a Discord‑formatted summary and save session history locally.

1. **Raid session builder** (squad size 2-5, player names, role weights, tips)
2. **Loot entry system** (item name, quantity, value; autocomplete from provided JSON database)
3. **Carry fee manager** (percentage deduction)
4. **Tip allocation** (per‑player fixed amount)
5. **Settlement dashboard** (gross, fees, tips, net, shares per player)
6. **Discord summary export** (formatted plain text)
7. **Session history** (localStorage, view/re‑load past sessions)
8. **Responsive design** (desktop, tablet, mobile)

---

## About BlackVault Gaming Collective

BlackVault Gaming Collective is a Bengaluru‑based gaming community operations company (founded 2022). It manages organised raid groups for extraction‑based multiplayer games. The leadership requires a transparent, auditable settlement tool to replace manual spreadsheet calculations.

**Operational context:** Raid sessions involve 2-5 players; each player may have a different contribution weight (e.g., Scout 1.2, Support 1.0, Carrier 0.9). A carry fee (percentage) may be deducted for boosting services. Tips may be given to individual players. Final shares must be calculated accurately and saved for future reference.

---

## Requirements

The freelancer will produce a fully functional front‑end web application. All requirements are testable.

### R1 - Raid Session Builder
- User can select squad size: **2, 3, 4, or 5** players (dropdown or buttons).
- For each player, the user can enter a **name** (text input, default "Player 1", "Player 2", etc.).
- For each player, the user can assign a **contribution weight** (numeric input, default 1.0, step 0.1, min 0.1, max 3.0). Weight determines share of net loot after fee and tips.
- For each player, a **tip** input (numeric, default 0, min 0).
- The UI must clearly label each player’s weight and tip inputs next to their name.

### R2 - Loot Entry System
- User can add a loot item by specifying:
  - **Item name** (text input)
  - **Quantity** (number, min 1)
  - **Value per unit** (numeric, in‑game currency, positive integer)
- The tool must provide **autocomplete suggestions** from a provided static JSON database (`BlackVault_ItemDatabase.json`) - matching item names as the user types.
- When an item is selected from autocomplete, the **value per unit** may be pre‑filled (if present in database), but user must be able to override it.
- Add button appends the item to a running list.
- Each added item displays: name, quantity, total value (quantity × unit value), and a remove button.
- The list must be editable (remove items only; no inline editing required - but clearing and re‑adding is acceptable).
- Total loot value is automatically recalculated after every addition or removal.

### R3 - Carry Fee Manager
- A numeric input field labelled **Carry Fee (%)** with default value 0, min 0, max 100, step 1.
- The fee is calculated as: `feeAmount = totalLootValue × (carryFeePercent / 100)`.
- Fee amount is deducted from total loot value **before** applying contribution weights and tips.

### R4 - Tip Allocation
- Tip inputs are per player (from R1).
- Tips are **fixed amounts** added directly to a player’s final share (do not affect weight calculation).
- Tips are deducted from the loot pool **after** the carry fee is removed.
- Net loot after fee and tips: `netLoot = totalLootValue − feeAmount − totalTips`.

### R5 - Settlement Dashboard
- Display the following values clearly:
  - **Gross loot value** (total from item list)
  - **Carry fee (% and amount)** - show both percentage and deducted amount
  - **Total tips** (sum of all player tips)
  - **Net loot after fee and tips** (gross − fee − tips)
  - **Final share per player** - calculated as:
    - `weightedTotal = sum of (player weight for all players)`
    - `baseShare = netLoot / weightedTotal`
    - `playerShare = baseShare × playerWeight + playerTip`
- Shares must be displayed in the same currency units (no decimals - round to nearest whole number).
- If net loot is zero or negative, display a warning and set all shares to zero.

### R6 - Discord Summary Export
- A button labelled **Export to Discord**.
- When clicked, generates a plain text summary with the following format (example):

 **Raid Summary**
  - Gross: 450,000
  - Fee (10%): 45,000
  - Tips: 5,000 (Player A)
  - Net: 400,000
  - Player A (Scout, weight 1.2): 160,000 + 5,000 tip = 165,000
  - Player B (Support, weight 1.0): 133,333
  - Player C (Carrier, weight 0.9): 120,000



- Format must be copy‑paste friendly (plain text, use bold markers as above or simple hyphens).
- The summary must include all players, their weights, and final shares.

### R7 - Session History (localStorage)
- A button labelled **Save Session** that stores the current session data (player names, weights, item list, carry fee, tips) in the browser’s localStorage.
- A **View History** button that displays a list of past sessions (e.g., by timestamp).
- User can click on a past session to **re‑load** all data into the current UI (overwriting current session).
- localStorage must persist across browser restarts (no expiration needed).
- No backend - all history is client‑side only.

### R8 - Responsive Design
- The layout must be usable on:
- Desktop (width ≥1024px)
- Tablet (width 768px-1023px)
- Mobile (width ≤767px) - stacked vertically, touch‑friendly buttons.
- All inputs and buttons must be large enough for touch on mobile (minimum 44×44px tap target).

### R9 - Default Data
- Pre‑load the role weight presets from `BlackVault_RolePresets.json` (provided asset). These are default weights; user can change them.
- Pre‑load item database for autocomplete - must not fail if JSON is missing (graceful fallback to empty list with console warning).

### R10 - File Structure & Delivery
- Deliver as a ZIP archive containing:
- `index.html`
- `style.css`
- `script.js`
- `data/` folder containing:
  - `BlackVault_ItemDatabase.json`
  - `BlackVault_RolePresets.json`
- No external dependencies (no CDNs) - pure vanilla HTML/CSS/JS. Exception: a simple font (e.g., system default) is allowed; no external libraries.
- The application must work without an internet connection after first download (all assets local).

---

## Data Assets (Provided to Seller)

These files will be placed in the `resources/` folder for the seller to include in their final deliverable.

| Asset | File Name | Content |
|-------|-----------|---------|
| Item value database | `BlackVault_ItemDatabase.json` | JSON array of objects with `name` and `value` fields (50+ items) |
| Role weight presets | `BlackVault_RolePresets.json` | JSON array of objects with `name` and `weight` fields (5 roles) |

The seller must **include these files** in the final ZIP so the tool can load them. The tool should use relative paths (e.g., `./data/BlackVault_ItemDatabase.json`).

---

## Deliverables

| # | Item | Format | Notes |
|---|---|---|---|
| 1 | Complete web application | ZIP (`BlackVault_RaidSharePro.zip`) | Contains HTML/CSS/JS + JSON assets |
| 2 | README.txt (optional) | Plain text | Short setup/usage instructions |

---

## File Naming Convention (Internal - for seller reference)

Inside the ZIP:
- Main HTML file: `index.html`
- CSS: `style.css`
- JS: `script.js`
- JSON assets: inside `data/` folder with original names.

---

## Scope Boundaries

### DO
- Use vanilla HTML/CSS/JS (ES6).
- Implement localStorage for history.
- Provide autocomplete using the provided JSON.
- Round all currency values to nearest whole number.
- Show loading indicator if JSON fetch fails (or fallback gracefully).
- Include comments in code for maintainability.

### DO NOT
- Use any backend or database (except localStorage).
- Require user registration or login.
- Use external APIs (no game API integration).
- Implement image recognition or file uploads.
- Include any form of real‑time collaboration (no WebSockets).
- Use paid fonts or assets that require licensing.

---

## Tool Requirements

- **Code editor:** Any (VS Code, Sublime, etc.)
- **Testing:** Must work on latest versions of Chrome, Firefox, Safari (desktop), and Chrome/Safari on mobile.
- **No build step** - plain HTML/CSS/JS only. No webpack, no npm.

---

## Quality Control / Pre‑Submission Checklist

Before final delivery, verify:

1. [ ] All HTML/CSS/JS files are included and linked correctly.
2. [ ] JSON asset files are included and load without errors (test offline).
3. [ ] Squad size dropdown changes number of player input rows dynamically.
4. [ ] Player name, weight, tip fields are editable.
5. [ ] Loot entry autocomplete works (matches item names from JSON).
6. [ ] Adding an item updates total loot and settlement dashboard.
7. [ ] Removing an item updates totals correctly.
8. [ ] Carry fee percentage updates fee amount and net loot.
9. [ ] Tip entries are reflected in settlement dashboard and Discord export.
10. [ ] Discord export generates readable text with all required data.
11. [ ] Save session stores current state in localStorage.
12. [ ] View history displays past sessions with timestamp.
13. [ ] Loading a past session correctly restores all fields (players, items, fee, tips).
14. [ ] Responsive layout works on mobile (stacked, buttons clickable).
15. [ ] No console errors (except intentional fallbacks if JSON missing - but with assets present, none).
16. [ ] All numeric rounding uses integer (floor/ceil/round to nearest whole number).
17. [ ] No placeholder text or hard‑coded test data remains.

---

## Acceptance Checklist

The delivery is complete **only if** every item passes.

1. [ ] `index.html` opens and displays the application without errors.
2. [ ] User can set squad size and see appropriate number of player rows.
3. [ ] User can add at least one loot item via autocomplete.
4. [ ] Total loot value updates correctly.
5. [ ] Carry fee (e.g., 10%) deducts correctly and net loot updates.
6. [ ] Adding a tip to a player increases that player’s share without altering others’ weight‑based share.
7. [ ] Settlement dashboard shows gross, fee, tips, net, and per‑player shares.
8. [ ] Discord export button produces text that includes all players and their final shares.
9. [ ] Save session and reload from history works correctly.
10. [ ] Application is responsive (test on mobile view in dev tools).
11. [ ] No external internet connection required after download.

---

## Evaluation Criteria

- **Functional completeness** - All features (session builder, loot entry, fee, tips, dashboard, export, history) work as specified.
- **Data persistence** - localStorage correctly saves and restores sessions.
- **Usability** - UI is intuitive, autocomplete helpful, layout clear.
- **Code quality** - Clean separation of HTML/CSS/JS, comments, no errors.
- **Responsiveness** - Works on all device sizes.

---

## Developer’s Choices

| Decision | Accepted Options |
|---|---|
| Autocomplete implementation | Datalist (native HTML) or custom dropdown - both fine |
| Layout approach | Flexbox or CSS Grid |
| Storage of history | Array of objects in localStorage, key `raidSessions` |
| Currency rounding | `Math.round()` or `Math.floor()` - must be consistent |
| JSON loading method | `fetch()` with relative path, or inline via `<script>` - any, as long as it works offline |

---

## Delivery Terms

- **Revisions included:** 1 round (bug fixes, minor UI adjustments, JSON loading corrections).
- **Delivery method:** ZIP archive via Fiverr messaging.
- **Expected timeline:** 7-10 days.

---

## Final Goal

The client (BlackVault Gaming Collective) will receive a self‑contained web tool that raid leaders can open on any device (no installation) to calculate fair loot settlements, apply carry fees and tips, and save session history. The tool reduces settlement time from ~15 minutes of manual calculation to under 2 minutes, and eliminates disputes by providing transparent, auditable results. The client can distribute the tool to all raid leaders within their communities.