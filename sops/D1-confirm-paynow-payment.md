# D1 — Confirm a PayNow payment (Aspire)

**Status: DRAFT — 6 Dec 2026, owner's answers added 7 Dec 2026. Not yet tested by anyone but the owner. Contains 🔴 gaps (see the box below). Do not treat the 🔴 steps as final.**

| | |
|---|---|
| **Purpose** | Make sure no customer is given gold for a PayNow payment that has not actually arrived in the company's bank account. |
| **Who does it** | The owner (today, even on holiday 🗣 5 Dec 2026) · backup: N or M — all three founders have bank access 🗣 5 Dec 2026 |
| **How often / trigger** | Every PayNow order that needs manual approval (path A) and a bank check of the orders the system approved by itself (path B). Path B: a **daily reconciliation** of the bank and Stripe amounts 🗣 7 Dec 2026 (the owner, by the balance check below). |
| **Access needed** | Admin portal (one login shared by the three founders 🗣 5 Dec 2026 — see "Never") · the company's Aspire account (each founder has their own bank access 🗣). Passwords: kept in 🔴 (no password manager yet — see `SUCCESSION.md` §3.4). |
| **Last tested / by** | **Not yet.** N and M have never done the daily count 🗣 7 Dec 2026. A practice run, owner watching, is on the owner action list (`STATUS.md`). |
| **Facts it relies on** | `admin-guide.html` (branch `admin`, commit `4064684`, read 6 Dec 2026) · `supabase/functions/screen-payment-proof/index.ts` and `CLAUDE.md` (`main`, commit `1cbc5d1`, read 6 Dec 2026) · owner, 5 Dec 2026: PayNow is confirmed in Aspire. |

> **🔴 Gaps in this SOP (need the owner):**
> 1. ✅ Aspire screen: **Transactions** — items and amounts only, no columns 🗣 7 Dec 2026.
> 2. ✅ Resolved 7 Dec 2026: the owner checks Aspire **only for orders that need review** 🗣; auto-approved orders are covered by the **daily reconciliation** 🗣 (below).
> 3. 🏦 Bank Check (the portal page that lists auto-approved orders to tick off) was **hidden on 22 Oct 2026** ✅. The daily balance check (Path B) is what is used instead 🗣. ⚠️ It compares **totals**, not orders — see the limit noted there.

---

## How the system decides (✅ code, read 6 Dec 2026)

When a customer uploads a PayNow receipt screenshot, the function `screen-payment-proof` reads it. **The AI only reads the figures off the picture; fixed code decides.** The order is **approved automatically, gold allocated, with no human looking at the bank**, only if **all** of these are true:

- the receipt shows the company as the recipient;
- the amount equals the order amount **to the cent**;
- a bank transaction reference is readable and has **not been used for any other order**, **or** the receipt shows this order's own number (`GE-TXN-…`);
- the date/time on the receipt, if shown, fits the order (not more than 24 h before it, not after it, not in the future);
- the same picture file (byte for byte) has not been used before.

Anything else goes to **manual review**, and the admin is emailed. A wrong recipient, a re-used picture or a re-used bank reference ends the order as failed.

**What the code cannot know:** whether the money really arrived. A well-edited screenshot with a new reference can pass. **The screenshot is never proof of payment. The credit in Aspire is.**

## Before you start
- You are in the admin portal and can open the order's 🧾 Proof (the screenshot).
- You can open the company's Aspire account (web or app) and see **incoming** credits.
- PayNow normally arrives in **Aspire** ✅ (`admin-guide.html`: "PayNow … assumed to be Aspire"). A customer who typed the company UEN by hand paid into **CIMB** ✅ — check CIMB too if nothing is found in Aspire.

## Path A — an order waiting for manual approval

Where: Admin portal → Buy Orders → filter **🔔 Needs review — has proof** ✅ (`admin-guide.html`).

1. Open the order. Note: **customer name / GE number, order number (`GE-TXN-…`), total SGD, grams, time the order was created**.
2. Open 🧾 Proof and look at the screenshot: recipient is Gold Evolution, amount, date, bank reference.
3. **Open Aspire → Transactions** 🗣 7 Dec 2026. The screen has **no columns**: each line is just the transaction item and its amount 🗣 7 Dec 2026. Find the incoming credit. Match:
   - **Amount** — exactly the order total, to the cent. Not "close".
   - **Date/time** — on or just after the order was created, and not before the receipt's date.
   - **Reference** — the credit's comment/reference normally carries the customer's order number `GE-TXN-…` or GE number ✅ (admin guide: helpful, not required). 🔴 Whether Aspire shows the payer's bank reference, so it can be compared with the screenshot's.
4. **Make sure this one credit has not already been used for a different order** — search the portal for the same amount and the same reference. One credit pays one order.
5. Only if amount, date and reference all match a real credit: click ✅ **Confirm**, choose the bar (the first one offered is the one the system would pick), click **Confirm & Allocate**. ✅ The admin guide says: *never confirm before the payment appears in your bank account — it creates a gold liability with no revenue.*

If the credit is **not there yet**, do not approve. PayNow is normally instant, so a missing credit after a few minutes is a warning sign, not a delay. See "If it goes wrong".

## Path B — an order the system approved by itself

These are already allocated. The bank check afterwards is what protects the company.

1. **Who:** the owner does it himself 🗣 7 Dec 2026; **N or M can also do it** 🗣 7 Dec 2026 (they need the shared admin login and their own bank access; they have **never done it yet** 🗣 7 Dec 2026).
2. **What:** at the end of the day, compare the **exact amount** of the portal's estimate with the real balance 🗣 7 Dec 2026. In the portal this is Daily Pricing → **💸 Cash Reserve for Payouts** ✅ (`admin-guide.html`, `admin` 4064684, 6 Dec 2026): the portal works out an estimate per account (last counted balance + completed PayNow orders and other income − sell-backs, paid withdrawals and recorded expenses). Type what the **Aspire and CIMB apps show now, and Stripe's balance**, then **Save Count**. The boxes show the difference from the estimate as you type.
3. **If the figures differ:** find out what caused the difference and write it in the **Reason for the difference** box for that account 🗣 7 Dec 2026 (box appears under the account; **the owner's rule: a difference must never be left without a remark** 🗣 7 Dec 2026. ⚠️ The portal does **not** enforce this — the box is optional there ✅ (`admin-guide.html`). Build task for the operations project: make the remark compulsory when a figure differs; see `STATUS.md`). A reason can be added later with "+ add reason" ✅. Each count is saved with its reason under *Recent counts* and in the Admin Log ✅.
4. Examples of causes the portal itself lists ✅: a customer who typed the company UEN by hand paid into **CIMB**, not Aspire (change that order to *Received in CIMB* under *Movements since the last count*); an expense or payout paid from CIMB; something a director paid personally; a Stripe payout destination not chosen yet.
5. **Finding the cause:** a difference is not left unexplained 🗣 7 Dec 2026. If the cause is not obvious, match each order the system approved that day (note contains `ai_screen:auto_approved` ✅) to a credit in Aspire → Transactions (Path A steps 3–4), then write what you found in the remark.

> ⚠️ **Limit of this check (✅ from the admin guide, 6 Dec 2026):** the estimate is *"worked out from our own records, not from the bank"* and has no bank feed. It shows that the **total** is wrong, not **which order** is missing. Two errors can cancel out. It is a good daily alarm, not a per-order proof. Stripe is not estimated (read from Stripe directly).

## "Done" looks like
- Every PayNow order shown as completed has a matching credit in Aspire (same amount, same date, one order per credit).
- No order waiting in "Needs review — has proof" for longer than the founders agreed. 🔴 Target time.

## If it goes wrong

| Symptom | What to do | Who |
|---|---|---|
| Credit not in Aspire; order still pending | Do **not** approve. Contact the customer neutrally: "We have not yet seen your payment in our account; please send us the bank's payment confirmation." Do not accuse. Wait; check again later. | Owner or N/M |
| Auto-approved order, no matching credit | Treat as urgent. Do not approve that customer's sell-back (✅ admin guide). Contact the customer neutrally and ask for the bank's own confirmation. If still unpaid: ⊘ **Void** the transaction (reverses the allocation for a savings purchase ✅; for a physical bar, stock must be corrected by hand ✅). Void keeps the record. | Owner · tell M (Compliance Officer) |
| Credit found but amount is different | Do not approve the order as is. 🔴 Policy: refund difference / ask top-up / reject? Owner to decide; do not improvise. | Owner |
| Same screenshot or same bank reference used twice | The system rejects this itself; if you see it on two orders, hold both and look at Aspire. | Owner |
| Customer paid but the order was failed (no proof within 3 h) | The admin can ↩ **Reinstate** a failed PayNow buy order after matching the credit ✅. Note: the hourly sweep must be on the version that skips reinstated orders ✅ (ops `CLAUDE.md`). | Owner |
| Many orders going to manual review at once | Possibly the AI service has run out of credit (Anthropic top-up, owner 🗣). See D2. | Owner → D2 |
| Suspected fake / edited receipt | Hold the order. Keep the screenshot (do not delete it). Tell M (Compliance Officer). 🔴 Whether and how to report suspected fraud is not yet written down; ask M. | M |

## How to spot a fake screenshot
The safe rule is: **do not try to judge the picture — check the bank.** A picture can be edited. Signs worth a second look, but none is proof either way:
- the amount, recipient or reference looks different in font/alignment from the rest;
- the date is old, in the future, or before the order existed (the system already rejects these);
- the reference is one already used on another order (the system rejects this);

## Never
- Never approve because the screenshot "looks right". **Only a credit in Aspire counts.**
- Never approve because the customer, an agent or anyone is pressing. Waiting a few hours is always safe.
- Never write the admin password, the PayNow ID, or any account number in a note, chat or email. Say *where* it is kept.
- Never tell a customer an untrue reason for a delay. Use neutral, true wording ("we have not yet seen the payment in our account").
- Never share the single admin login outside the three founders. (Build task, ops project: one admin account per founder — then every approval shows who did it.)

---

## Still to answer (owner)
1. Aspire → Transactions: which filter or columns do you use when you check a review order?
2. Unexplained difference at the daily count: who do you tell, and after how long?
3. Has N or M ever done the daily count? (A practice run, with you watching, would let us mark this SOP tested.)

## Not legal advice. ⚖️ points for the LAWYER VISIT row
- None added by this SOP.
