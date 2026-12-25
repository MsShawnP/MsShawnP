# MsShawnP — Decisions Log

Permanent record of choices that should survive session turnover. If a decision is reversed,
strike it through and add the replacement below; don't delete. This repo is public: keep entries
short and free of internal-only notes.

Entries marked **[for owner review]** were decided by a session without the owner and are flagged
for after-the-fact review.

---

### 2026-12-11 — D1. Add HANDOFF, DECISIONS and FAILURES. [for owner review]
- **Decision:** Create the three missing state files, modelled on the sibling Cinderhaven repos, and keep them short.
- **Why:** The /improve batch brief requires them; the 2026-10-01 audit flagged their absence. The repo is public, so they hold only what a stranger may read.

### 2026-12-11 — D2. An improve pass logs figure mismatches and edits no figure in README.md. [for owner review] (figure hold superseded by D6, 2026-12-12)
- **Scope:** every figure in README.md: dollar amounts, counts and rates in table rows, row-count and dataset-size claims, and tool or live-link totals.
- **Decision:** This pass found one mismatch. README says "1.2M-row dataset" for the Retail Velocity Decision Tool; canon has 1,323,569 scan rows (1.3M). The figure was left as is and logged in HANDOFF under Needs you.
- **Why:** Figures on the public profile are the owner's call, and the batch brief says to log mismatches, not change them.

### 2026-12-11 — D3. Leave the vendored canon at the 2026-10-01 copy. [for owner review]
- **Decision:** This pass changed no vendored canon file: neither `reference/canonical_values.json` nor `reference/supersedes.txt`. Any refresh goes through `scripts/refresh_canonical.py`, never a hand edit.
- **Why:** Edits to vendored canon files are owner-class. README was checked by hand against the newer retired-figure list (generated 2026-12-03): no hits. Refreshed 2026-12-18 on the owner's yes (D7).

### 2026-12-11 — ~~D4. Leave the Data Standards Cheat Sheet row without a live link.~~ [for owner review] (superseded by D6, 2026-12-12)
- **Decision:** Keep the "—".
- **Why:** lailarallc.com/standards answers, but the 2026-10-01 audit noted that page lags its repo. Whether to link it is a positioning call.

### 2026-12-11 — D5. Point CLAUDE.md at the design system by a relative path. [for owner review]
- **Decision:** `../../reference/lailara-design-system/LAILARA_DESIGN_SYSTEM.md`, valid from `projects/active/`.
- **Why:** The old `../lailara-design-system` path did not exist. A relative path avoids putting a local user path in a public file. CLAUDE.md also names the location for any other clone.

### 2026-12-12 — D6. Owner rulings on D2 and D4.
- **Decision:** The owner ruled on both open items. The Retail Velocity row changes to "1.3M-row dataset" (supersedes the D2 hold). The Data Standards Cheat Sheet row links lailarallc.com/standards (supersedes D4).
- **Why:** 1.3M matches canon (1,323,569 scan rows). The standards page is live and the owner chose to link it.

### 2026-12-18 — D7. The canon copy is refreshed, and CI checks the printed figures.
- **Decision (owner):** merge the canon refresh and these notes. The reference figures are the 2026-12-03 copy (61 retired figures checked, was 41). CI now also runs `scripts/render_canon_figures.py`.
- **Scope:** the figures README.md prints today that have a canon key: 16,917 deductions, the ~42% win rate, the 1.3M-row dataset. `reference/typed_figures.tsv` lists them. Figures with no key are in `reference/typed_unkeyed.tsv`: $508K, $674K, two-thirds.
- **Why:** the older list named three figures the new opening no longer prints, so the check would have failed.

### 2026-12-24 — D8. The profile follows the three lanes, with no AI in its copy.
- **Decision (owner):** three lane headings, in this order: Data Operations, Data & Process Hygiene, Business Intelligence. Rebate payouts and campaign analytics are sub-groups of Business Intelligence. The opening line mirrors the Home page.
- **Scope:** README.md: the opening line, second paragraph, section headings, lead lines, table rows and closing line.
- **Why:** AI auditing is no longer on the site, and the profile should say what the site says.

### 2026-12-24 — D9. The three invoice process rows link the live page only. [for owner review]
- **Decision:** no repo link on those rows, the same as the other two Data Operations rows.
- **Why:** a visitor cannot open those repos.
