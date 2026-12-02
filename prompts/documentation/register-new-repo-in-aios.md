# Prompt: Register a New Git Repository in the AIOS System

**Category:** documentation
**Created:** 2026-12-01
**Reusable:** YES — use whenever a new repo is discovered or added to the workspace

---

## Purpose

When a new git repository is found inside or related to `piranav_aios/`, register it across all AIOS files so future sessions know where it lives, which GitHub account to use, and how to push to it.

---

## Files to Update

1. **`CLAUDE.md`** — Repository Map table, Rule 5 (Push to Correct Repo), Rule 6 (GitHub Account)
2. **`source-map/README.md`** — Git Repository Map section
3. **Memory** — `piranav-workflow-rules.md` if push/account rules change

---

## Information to Gather First

- Local path of the repo
- Remote URL (`git remote -v`)
- Default branch
- GitHub account (org or user) that owns the remote
- Purpose / what the repo is used for
- Push frequency and who triggers it

---

## Output Format

Add one row to each table in CLAUDE.md (Repo Map, Rule 5, Rule 6) and one row to source-map Git Repository Map. Keep descriptions concise — one line per repo.
