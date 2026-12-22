# Review report

## Scope and sources

- **File / section reviewed:** `user-guide.md` → "Share a view-only link" → Steps and Check the result.
- **Product context:** Canva on the web (canva.com, desktop browser), intended reader = student event organizers sharing a poster with classmates.
- **Instructions used:** project [AGENTS.md](AGENTS.md) pasted before the passage. The request was bounded to this one section.
- **Source evidence (official Canva help):**
  - [Canva Help — secure sharing](https://www.canva.com/help/secure-sharing-designs-canva/): under a collaboration link, "select Anyone with the link" and "set the permission to Can view or Can comment"; "Can view links show real-time design updates."
  - [Canva Help — sharing permissions](https://www.canva.com/help/sharing-permissions/): access can be given, requested, or removed.

## AI review and my decision

- **Tool / date:** Chat AI (this session), 2026-12-22.
- **Task given:** Review only the "Share a view-only link" section. Follow AGENTS.md. Use only the supplied passage and the source above. Flag unclear prerequisites or results. Propose at most three small changes. Keep product facts and exact UI labels unchanged. Return suggestions first; do not publish.

**AI suggestions received (3):**

1. *In Step 3, the menu wording "Open the permission menu and select Can view" does not match the official help, which names the setting "Anyone with the link" then "Can view".* Reason: a first-time reader may not find a control called "permission menu". Check needed: confirm the exact Share-menu labels in a live free account.
2. *In Before you start, add that the reader must be signed in to Canva.* Reason: the sharing steps assume an active session. Check needed: confirm whether sharing requires sign-in.
3. *In Check the result, specify that the second browser should be signed out or incognito.* Reason: an already-signed-in collaborator session could give a misleading result. Check needed: confirm the view-only behaviour in a clean session.

**My decisions:**

| # | Decision | Reason |
| --- | --- | --- |
| 1 | **Revise** | Useful and source-backed, but the AI's own replacement is not yet verified in the product. I keep the label **Can view** unchanged and will add the "Anyone with the link" wording only after a live check. Not published yet. |
| 2 | **Reject** | The guide's previous section already establishes signing in; adding it here repeats a known prerequisite and the reader context is unchanged. |
| 3 | **Accept** | This improves the observed result without changing any product fact or UI label. It was applied as a small, explainable edit in `user-guide.md` and saved in a separate commit. |

**Applied change (accepted item 3):**

- Before: `Open the copied link in a different browser. Confirm that the poster opens and that a viewer can read it but cannot change the design.`
- After: `Open the copied link in a different, signed-out browser (or an incognito window). Confirm that the poster opens and that a viewer can read it but cannot change the design.`

Items 1 and 2 are recorded here rather than silently applied. No suggestion was published before review.

## Feedback and checks

- **Session 7 PR:** [PR #1 — Add FAQ for Canva poster tasks](https://github.com/jbzy2phgvp-bot/wish/pull/1), merged into `main` (merge commit `ce3f7a6`).
- **Peer feedback:** A classmate comment was **not yet posted**. The PR description states "Awaiting a classmate comment. Response and revision will be added on this same branch before merge." No peer comment or author response was fabricated. This remains an open requirement for the course.
- **Actual tests performed:**
  - Markdown links checked locally: `README` → `quick-start.md`, `user-guide.md`, `faq.md`; `user-guide.md` → `assets/task-1.png`. All targets exist in the repository.
  - PR diff checked: PR #1 changed exactly `faq.md` and the README FAQ link; mergeable = true; merge confirmed by GitHub API.
  - Product tasks in Canva: **not tested** in this environment (no Canva account access). FAQ answers are backed by official help pages, with local tests marked pending in `faq.md`.

## Limits

- Canva UI labels, account limits, and the view-only sharing behaviour were **not tested** in a live account; no paid account or product access was available. These are marked "Local test: pending" in `faq.md` and listed in the "Notes for verification" section of `user-guide.md`.
- `assets/task-1.png` is an illustrative control diagram, not a real Canva screenshot. Replace it with a real capture from the reader's own account before final submission.
- The classmate PR comment and the author's response are **not yet completed**. This is an honest outstanding item, not a passing result.
- No style-guide, SKILL.md, new PR, Issue, or website deployment was added, as required by the Session 8 brief.
