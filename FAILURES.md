# MsShawnP — Failure Log

What was attempted that didn't work, why, and what was tried next. Lower bar than DECISIONS.md:
capture failures even when they didn't produce a durable rule. This repo is public: keep entries
short.

---

## Format

### YYYY-MM-DD — short title
- **Tried:**
- **What happened:**
- **Next:**

---

### 2026-12-11 — LinkedIn link cannot be checked by script
- **Tried:** Status check on every README URL (92).
- **What happened:** linkedin.com returns 999 to unauthenticated requests; every other URL returns 200.
- **Next:** Check the LinkedIn link by hand in a browser.
