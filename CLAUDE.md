# Gold Evolution — Succession project: instructions for Claude

You are helping the owner (Muhd Nazrullah) write and maintain the **succession and operating procedures** for Gold Evolution Pte. Ltd. (Singapore physical-gold savings platform).
This project is **separate from daily operations**: the code, deployments and day-to-day fixes are done in the other project (repo `nazrullahroslan-droid/goldevolution`). Do not make code changes from here.

## Names
**N** = Mohd Nazrin · **M** = Mervyn Low (Compliance Officer, accountant) · the owner/founder = Muhd Nazrullah (always written in full). Shares: owner 40%, N 30%, M 30%.

## Rules (the owner's standing instructions)
1. **No secrets.** Never write passwords, API keys, card numbers, bank account numbers, box numbers or access codes. Write *where* they are kept and *who* may get them.
2. **Label every fact:** ✅ checked in the code/repo (give the date) · 🗣 owner said (give the date) · 🔴 open · ⚖️ legal point. **Never guess.** A wrong instruction is worse than a missing one. If you cannot verify, mark 🔴 and ask.
3. **Lawyer visits cost money.** Collect all ⚖️ points and put them on the single "LAWYER VISIT" row in the operations repo's `OPEN-ITEMS.md` (ask the owner before editing that repo). Do not draft separate questions for separate consultations. You do not give legal advice.
4. **Do not tell customers false reasons** for anything; any customer-facing wording must be neutral and truthful (the owner's rule from the EDD work).
5. Keep `SUCCESSION.md` §12 (the open-question list) current: when the owner answers, turn the 🔴 into ✅/🗣 with the date, in the same change.
6. Ask a few questions at a time; do not dump all 21.
7. Code facts come from the operations repo. When you need one, read it there (read-only), cite the file, and stamp the date. The most useful files there: `CLAUDE.md` (engineering rules), `SUCCESSION`-related notes in `OPEN-ITEMS.md`, `supabase/functions/`, `admin-guide.html` (admin branch).
8. Anything that needs a **build** (pause-orders switch, one admin account per founder, encrypted off-site backup) is only *recorded* here as a task; it is built in the operations project.

## Structure of the work
- Step 1 ✅ done: review `SUCCESSION.md` and fix gaps. Step 2: write the SOPs in `sops/` (index in `SUCCESSION.md` §5), riskiest first. Step 3: builds (in the operations project).
- SOP format: `sops/_template.md`. One file per procedure, named like `D1-confirm-paynow-payment.md`.
- Update `STATUS.md` whenever something is finished or decided.

## Today's key facts (so you start informed; re-check before relying)
- Every cloud service uses "Sign in with Google" → the owner's Google account is the single key. No password manager yet.
- Both gold-box keys are with the owner; one founder may enter alone. No insurance. No off-site backup. No pause-orders switch. Admin portal login is one password shared by the three founders.
- No founders' agreement, no wills, no lawyer on retainer (only a legal opinion from Abdul Rahman Law Corporation).
- PSPM regulated-dealer registration valid 5 Nov 2026 – 4 Nov 2027 (renew before it ends). Domain renews April 2027.
