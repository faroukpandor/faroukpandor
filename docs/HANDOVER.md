# Handover — Farouk Pandor portfolio work (public-safe)

**Last updated:** 2026-12-22 · **Branch:** `arena/bb6c72e9-faroukpandor` (base `master` @ `31d60f8`) · **Status:** active, not merged

This file is written for the next human or AI agent that picks up this work. It contains **no personal data**. Personal and sensitive material is listed by location only, in the git-ignored `private/` folder (see §6).

---

## 1. Repository map (read this first)

| Repo | Visibility | Role | Notes |
|---|---|---|---|
| `faroukpandor/faroukpandor` | public | Historical source repo; this working repo | Was a fork of the deprecated Netlify Victor Hugo template. Current branch replaces it with a plain Hugo site (see §2). |
| `faroukpandor/faroukpandor.github.io` | public | **Live public site** — `https://faroukpandor.github.io/` | Hand-written static multi-page site, default branch `main`, last push 2026-12-21. Its README says it is the canonical public presentation layer. |
| `faroukpandor/fpcc` | private (intended) | Private control centre for internal operations | Named in the public README. **Not accessible to the agent in this session** (GitHub returned "Resource not accessible by integration"). Confirm it exists and who can access it. |

**Important:** the public site repo already exists and is live. The Hugo scaffold on this branch is a *parallel* site and must not be merged to `master` without a decision (see §4).

Related history:
- PR #1 `faroukpandor/faroukpandor` — "docs: establish premium personal-brand GitHub Pages architecture" — **merged**.
- PR #2 `faroukpandor/faroukpandor` — "Replace the deprecated boilerplate with a static, evidence-graded portfolio site" — **closed** (branch `arena/1eb3482f-faroukpandor`). This is an earlier attempt at the same goal. Read it before redoing the work.

---

## 2. What has been done on this branch

Commit `6f499ed` (pushed):
- Removed the Victor Hugo scaffold: webpack, Babel, node-sass, PostCSS, npm files, the empty theme submodule (`.gitmodules`), `netlify.toml`, Gitpod, Renovate/Dependabot, upstream issue/PR templates.
- Added a minimal Hugo site in `site/`: `config.toml`, one stylesheet (`site/assets/css/main.css`), layouts (`baseof`, `single`, `list`, `index`, `404`, partials), and a home page labelled "in development".
- Kept the 2025 "Strategy for Monetizing Passions" article as `site/content/strategy-monetizing/index.md`, labelled **HISTORICAL**.
- Added `.github/workflows/pages.yml`: builds on push to `master` and this branch; deploys only from `master`.
- Moved personal and sensitive docs (`docs/SARTORIAL/`, `docs/PERSONAL-BRAND/`) out of the tracked tree into the git-ignored `private/` folder.
- Added `private/` and `dist/` to `.gitignore`.

**Verified:** `hugo --source site --destination ../dist --minify` succeeds with Hugo 0.172.1. Scans of staged files and `dist/` found no email addresses or phone numbers.

**Not verified:** the GitHub Actions workflow has never run. The site has not been viewed in a browser. The live site could not be fetched from the sandbox.

**Caveat:** the sensitive docs were removed from the current tree only. They still exist in this repo's git history. See §5.

---

## 3. Environment limits for agents

- Outbound network is limited to: `github.com`, `codeload.github.com`, `api.github.com`, `registry.npmjs.org`, `pypi.org`, `files.pythonhosted.org`. **The live site and GitHub release-asset downloads are blocked.**
- Hugo was obtained from the PyPI wheel `hugo==0.172.1` (binary at `hugo/binaries/hugo` inside the wheel). The binary is not stored in the repo.
- Python tools used for PDF/OCR work: PyMuPDF, reportlab, Pillow, numpy, opencv-headless, rapidocr-onnxruntime. Install into a venv under `/tmp`, not into the repo.
- Email is only available through the connected Gmail connector. The agent cannot verify the "Sent" folder without it.

---

## 4. Decisions needed from the owner (do not act on these without approval)

1. **Which repo is the public site?** Options: (a) keep `faroukpandor.github.io` as the live site and retire this repo's Hugo experiment; (b) migrate that site to Hugo and use this repo as source. Default recommendation: **(a)**, because it is already live and its README sets the boundary. Do not merge this branch to `master` until decided.
2. **GitHub Pages source for `faroukpandor/faroukpandor`:** it is currently `legacy` from `master` and shows `errored`. Merging this branch as-is would change what that project site serves. Decide first.
3. **Historical exposure remediation** (§5).
4. **Repo visibility:** whether `faroukpandor/faroukpandor` should be made private. Changing it breaks Pages on a free plan.

---

## 5. Urgent: sensitive material in public git history

`faroukpandor/faroukpandor.github.io`'s README records that **personal identity documents were removed from the current commit only**. Per that README, the history still contains a degree certificate, a national service certificate, CVs, an application letter and a personal profile with identity and banking details. The same applies to this repo's `docs/SARTORIAL/` and `docs/PERSONAL-BRAND/` material.

Deleting files does not remove them from history. The owner must decide on remediation. Options include rewriting history (e.g. `git filter-repo`, followed by a force-push and a coordinated update of all clones), and rotating any exposed credentials. **Agents must not rewrite history or force-push without explicit approval.**

---

### Status update — 2026-12-22 (PR #3 merged; Pages still legacy)

- **PR #3 merged** into `master` as `d4d8b3f` (owner's decision). `faroukpandor/faroukpandor.github.io` is untouched.
- **Pages source not switched.** The session token gets HTTP 403 on `PUT`/`POST /repos/faroukpandor/faroukpandor/pages`, even with admin permission on the repo. The owner must set Settings → Pages → Source = **GitHub Actions** in the web UI (https://github.com/faroukpandor/faroukpandor/settings/pages). Until then the deploy job on `master` succeeds but the Pages build stays legacy.
- **Check after switching:** the "Build and deploy site" workflow on `master` should deploy the `dist/` artifact; then verify https://faroukpandor.github.io/faroukpandor/ (or the custom path if the repo is renamed).

### Status update — 2026-12-22 (live page and Phase B)

- **The project Pages site now shows this repo's README** (legacy build of `master` renders root Markdown). The README contains no personal data, but it is public. Its link to `docs/HANDOVER.html` will not resolve on legacy Pages. Switching the Pages source to GitHub Actions (§ above) fixes this.
- **Phase B is fully scoped:** 198 internal paths (docs/, templates/, data/ and three root standards files) are listed in `private/purge-site-PHASE-B-FULL.txt`. A dry run removes them and leaves no personal files, but drops history from 688 to about 222 commits. That is a decision for the owner, and it stays on hold until a private copy is confirmed.

### Status update — 2026-12-22 (history cleanup)

- **Dry runs done (not pushed):** `git filter-repo` on local mirror copies removes all personal-document paths from every branch. Public site: 688 → 685 commits. Working repo: 531 → 509 commits. Both pass `fsck` and show no sensitive paths afterwards.
- **Not yet done:** the force-push to `faroukpandor/faroukpandor.github.io` and `faroukpandor/faroukpandor`. The agent may only push to this working branch, so the owner or an authorised operator must run the runbook.
- **Runbook and path lists:** kept privately in `private/HISTORY-CLEANUP-RUNBOOK.md` (not in git). Phase A removes personal documents. Phase B (internal operations and evidence records on the public site) is on hold until a copy is confirmed in the private store.
- **Also required after the force-push:** a GitHub Support request to purge cached views and `refs/pull/*`, since the public site has about 15 open PRs.
- **Private store:** still to be created. Suggested: a new private repo `faroukpandor/farouk-private-records`, or `faroukpandor/fpcc` if it is accessible.

## 6. Where sensitive material lives (not in git)

- `private/` (git-ignored, sandbox only): the moved SARTORIAL and PERSONAL-BRAND docs, the restored reference letter PDF, and a private handover file with the outreach log and contact details. **This folder exists only in the agent sandbox workspace and is not backed up.** Move it to a private repo or the `fpcc` control centre. Do not commit it to any public repo.

---

## 7. Work that cannot be done by an agent (human actions)

- Change GitHub settings: Pages source, repo visibility, branch protection, deleting or rewriting history.
- Send or confirm emails to schools and government. Any new outreach needs the owner's approval, and the owner must check that a message was actually sent before retrying.
- Verify licensing and legal status. The SARTORIAL docs say school uniforms and protective clothing are reserved activities and that SI No. 76 of 2021 restricts school uniform imports. These must be confirmed with the relevant Botswana authorities. No agent can confirm them.
- Obtain school approval, written permission to use school crests or names, and consent for any work involving minors.
- Sign contracts, commit funds, or buy paid services. The governance standard requires explicit approval for any paid cost.
- Verify the professional record and credentials. Only evidence-checked claims may be published.
- Review the live site in a browser and approve any merge.

---

## 8. Prioritised backlog

**P0 — Repo and security**
1. Owner decides the canonical public site (§4.1) and the Pages source (§4.2).
2. Owner decides on history remediation for personal material (§5).
3. Confirm `faroukpandor/fpcc` exists and is private; give the agent access if it should hold internal records.
4. Confirm the public site's `documents/personal/` contents are only public reference material (the README says the personal documents were removed; the beekeeping circular images remain).

**P1 — Site**
5. Decide whether this branch's Hugo site is kept or closed in favour of `faroukpandor.github.io`.
6. If kept: validate the workflow in a test run; fix any issues; then enable Pages source "GitHub Actions" on the repo.
7. If the public site is kept: check its own `npm test` and `npm run verify` scripts, and the `docs/content-drafts/` material.

**P2 — Evidence and content**
8. Build the evidence register for professional claims (VERIFIED / DOCUMENTED / SELF-REPORTED / HISTORICAL / UNVERIFIED / REQUIRES CONFIRMATION).
9. Confirm the status of the historical enterprise names before publishing them.

**P3 — SARTORIAL programme (see `private/docs/SARTORIAL/` for the full documentation)**
10. Track replies to the 16 December 2026 outreach. Check the Gmail Sent folder for the six messages that were rate-limited.
11. Find a verified new contact route for the school whose address bounced.
12. Complete the legal and licensing gate before any production or import.
13. Build the product master list and sample plan.

---

## 9. Guardrails (from the repo's own governance docs)

- Free-first: no paid services, subscriptions or APIs without explicit approval.
- Static-first: no server-side infrastructure for the core site.
- Evidence labels on every substantive claim.
- Historical concepts are never presented as current enterprises.
- Client and third-party assets are never presented as owned by Farouk.
- Never commit personal data, supplier quotations, buyer briefs, contracts or credentials to a public repo.
- Reference: `docs/ENTERPRISE-COLLECTIVE-GOVERNANCE-AND-FREE-RESOURCE-STANDARD.md`.

---

## 10. How to resume (for an agent)

1. `git fetch origin && git checkout arena/bb6c72e9-faroukpandor` (this branch only; do not create others).
2. Read this file, then `private/HANDOVER-PRIVATE.md` if it exists in the workspace.
3. Check the current state: `gh repo view faroukpandor/faroukpandor.github.io`, `gh pr list --state all`.
4. Build check: fetch Hugo from PyPI (see §3), then run `hugo --source site --destination ../dist --minify`.
5. Before any push: scan staged files for email addresses, phone numbers and personal identifiers.
6. Do not merge or change GitHub settings without the owner's approval.
