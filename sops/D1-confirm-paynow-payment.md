# D1 — Confirm a PayNow payment (Aspire)

**Status: FINAL (content) — 7 Dec 2026. Every rule below is from the code (✅) or the owner (🗣). One thing is outstanding: N and M have not yet practised it (owner action list in `STATUS.md`); "Last tested" stays "Not yet" until they do.**

| | |
|---|---|
| **Purpose** | Make sure no customer is given gold for a PayNow payment that has not actually arrived in the company's bank account. |
| **Who does it** | The owner (today, even on holiday 🗣 5 Dec 2026) · backup: N or M — all three founders have bank access 🗣 5 Dec 2026 |
| **How often / trigger** | Every PayNow order that needs manual approval (path A) and a bank check of the orders the system approved by itself (path B). Path B: a **daily reconciliation** of the bank and Stripe amounts 🗣 7 Dec 2026 (the owner, by the balance check below). |
| **Access needed** | Admin portal (one login shared by the three founders 🗣 5 Dec 2026 — see "Never") · the company's Aspire account (each founder has their own bank access 🗣). The admin password is **kept in the vault** 🗣 7 Dec 2026 (the vault is being set up first — `SUCCESSION.md` §3.1; until it exists, ask the owner). |
| **Last tested / by** | **Not yet.** N and M have never done the daily count 🗣 7 Dec 2026. A practice run, owner watching, is on the owner action list (`STATUS.md`). |
| **Facts it relies on** | `admin-guide.html` (branch `admin`, commit `4064684`, read 6 Dec 2026) · `supabase/functions/screen-payment-proof/index.ts` and `CLAUDE.md` (`main`, commit `1cbc5d1`, read 6 Dec 2026) · owner, 5 Dec 2026: PayNow is confirmed in Aspire. |

> **Facts settled 7 Dec 2026 🗣:** the owner checks Aspire only for orders needing review; the daily balance check covers the rest; Aspire → Transactions shows item and amount only; a difference always gets a remark; N and M have never done the daily count.
> 🏦 Bank Check (portal page, per-order tick-off) has been hidden since 22 Oct 2026 ✅; the daily balance check is used instead, and it compares **totals**, not orders (see Path B).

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
3. **Open Aspire → Transactions → Past** 🗣 7 Dec 2026. Each line is just the item and the amount (no columns); lines are grouped under a **day heading** (e.g. "Sun, 06 Dec 2026") and **no time is shown** (owner's screenshot, 7 Dec 2026). A PayNow credit looks like **`Paynow - GE-TXN-001669`  `+ SGD 50.00`** ✅. Use the search box at the top. Match:
   - **Order number** — the item text carries the order number. It must be the **same number** as the order (`GE-TXN-001669`).
   - **Amount** — exactly the order total, to the cent, with a **+** (money in). Not "close".
   - **Day** — the day heading is the order's day, or the day after.
   - The order number appears in the item because the app's PayNow QR carries it ✅ (checked by the owner in the DBS and OCBC apps, 16 Oct 2026; other banks not tested ✅ ops `CLAUDE.md`). If no item carries the order number: do **not** approve on amount alone — see the table below.
4. **Make sure this one credit has not already been used for a different order** — search the portal for the same amount and the same reference. One credit pays one order.
5. Only if order number, amount and day all match a real credit: click ✅ **Confirm**, choose the bar (the first one offered is the one the system would pick), click **Confirm & Allocate**. ✅ The admin guide says: *never confirm before the payment appears in your bank account — it creates a gold liability with no revenue.*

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
- No order waits in "Needs review — has proof" for more than **1 hour** 🗣 7 Dec 2026.

## If it goes wrong

| Symptom | What to do | Who |
|---|---|---|
| Credit not in Aspire; order still pending | Do **not** approve. Contact the customer neutrally: "We have not yet seen your payment in our account; please send us the bank's payment confirmation." Do not accuse. Wait; check again later. | Owner or N/M |
| Auto-approved order, no matching credit | Treat as urgent. Do not approve that customer's sell-back (✅ admin guide). Contact the customer neutrally and ask for the bank's own confirmation. If still unpaid: ⊘ **Void** the transaction (reverses the allocation for a savings purchase ✅; for a physical bar, stock must be corrected by hand ✅). Void keeps the record. | Owner · tell M (Compliance Officer) |
| Credit found but **less** than the order total | **Ask the customer to top up, then approve the order** 🗣 7 Dec 2026. Neutral wording only: "We received S$X of the S$Y; please send the remaining S$Z." The customer quotes the same order number; **approve when the credits quoting that order number add up to the total** 🗣 7 Dec 2026. | Owner or N/M |
| Credit found but **more** than the order total | **Refund the excess** 🗣 7 Dec 2026, then approve the order for its own total. (How the refund is paid and recorded is outside this SOP.) | Owner |
| No Aspire item carries the order number | Do not approve on the amount alone. Also check CIMB (a customer who typed the UEN by hand pays there ✅). If still nothing: ask the customer for the bank's own payment confirmation, neutrally. 🗣 7 Dec 2026 (owner agreed). | Owner or N/M |
| Same screenshot or same bank reference used twice | The system rejects this itself; if you see it on two orders, hold both and look at Aspire. | Owner |
| Customer paid but the order was failed (no proof within 3 h) | The admin can ↩ **Reinstate** a failed PayNow buy order after matching the credit ✅. Note: the hourly sweep must be on the version that skips reinstated orders ✅ (ops `CLAUDE.md`). | Owner |
| Many orders going to manual review at once | Possibly the AI service has run out of credit (Anthropic top-up, owner 🗣). See D2. | Owner → D2 |
| Suspected fake / edited receipt | Hold the order. Keep the screenshot (do not delete it). **The owner decides; no need to wait for M** 🗣 7 Dec 2026, but **the owner must keep N and M informed** 🗣 7 Dec 2026. Whether suspected fraud must be reported, and to whom: ⚖️ see below. | Owner → inform N and M |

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

## Not legal advice. ⚖️ points for the LAWYER VISIT row
- ⚖️ If a payment is suspected fake or fraudulent: is there a duty to report, to whom, and by when? (Proposed for the single LAWYER VISIT row in the operations repo's `OPEN-ITEMS.md` — owner agreed 7 Dec 2026; added to the row — see `STATUS.md`.)
