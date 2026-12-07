# Status — 6 Dec 2026 (updated)

## Done
- `SUCCESSION.md` rewritten from zero (5 Dec 2026), 12 parts; sections A–E of the open questions answered by the owner; review pass done; a "readiness check" (what N and M could do if the owner were unavailable tonight) added to section 2.
- Moved into its own private project on 6 Dec 2026 (owner's request) so the operations project stays for daily work.

- **SOP D1 (confirm a PayNow payment) drafted, 6 Dec 2026** → `sops/D1-confirm-paynow-payment.md`. Code facts checked in the operations repo (`main` 1cbc5d1, `admin` 4064684). **Important finding:** the system auto-approves PayNow orders that pass the AI screen *before* the bank is checked, and the Bank Check page was hidden on 22 Oct 2026. Owner answered 7 Dec 2026: manual check only for review orders; daily bank/Stripe reconciliation covers the rest; Aspire → Transactions. 7 Dec: the daily check = portal Cash Reserve estimate vs real balances, owner or N/M, reason written for any difference. Still open: Aspire columns, escalation of an unexplained difference, N/M practice run.

## Owner action list (things only the owner can do, in this order)
1. **Google account:** 2-step verification with a passkey or security key; print backup codes; set up Google Inactive Account Manager naming N and/or M.
2. **Password manager** shared by the three founders, emergency access on; record the login method for each service (`SUCCESSION.md` §3.4).
3. **Add N and M as owners/members** at Supabase, Netlify, GitHub, Stripe, Resend, Anthropic, Namecheap (where allowed).
4. **Box keys:** give one of the two keys to N or M; ask Certis CISCO what it needs if a key is lost, and what its liability for the contents is.
5. **Company billing:** decide whether the company (not the owner's personal card) should pay the providers; confirm Netlify Pro fee, the S$275.29 reimbursement, WAPI Sender cancellation (renews 11 Dec).
6. **Compliance:** tell Claude what M decided on the S$20,000 point; say when to switch on the approved EDD wording (`EDD_TEMPLATES_APPROVED`).
7. **Lawyer visit:** founders' agreement, wills / how shares pass, authority to act, insurance, bank / box authority (list in `SUCCESSION.md` §10 and the ops repo `OPEN-ITEMS.md`).

- **Build task (ops project):** make the "Reason for the difference" box compulsory in the daily cash count when a figure differs (owner's rule 7 Dec 2026; portal makes it optional today).
- **Owner action:** practice run — N and M each do the daily count once with the owner watching (D1 "Last tested").

## Next (Claude + owner)
- **Step 2 — SOPs.** First three: (a) ~~confirm a PayNow payment~~ drafted — still needs the owner's answers (Aspire screen; do auto-approved orders get checked afterwards?); (b) the monthly gold count — who goes, which portal figure to count against, what to do on a mismatch; (c) delivering a bar — steps from "paid" to "customer has it", ID check.
- **Step 3 — builds (operations project):** pause-new-orders switch · one admin account per founder · encrypted off-site backup. Also pending there: chat-assistant prompt update for the new FAQ; `EDD_TEMPLATES_APPROVED` switch.

## Open questions still unanswered (see `SUCCESSION.md` §12)
Spare-key arrangement · who may approve bank transfers alone · registered address and ACRA dates · insurance decision · the actual savings-gold purchase trigger · source of manual gold price · who holds the company Gmail's recovery · deputy for the Compliance Officer.
