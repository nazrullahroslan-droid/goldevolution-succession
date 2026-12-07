# Gold Evolution — Succession & Continuity Runbook (v2, rewritten 5 Dec 2026)

> **Why this exists.** If the founder cannot run the business — illness, death, or simply
> unreachable — someone must be able to **protect the customers**, keep the essential
> services alive, and then either **continue** or **wind down in an orderly way**.
>
> **This file contains NO passwords, keys, box numbers or account numbers.** It says *where*
> they are kept and *who* to ask. Secrets live in the vault (§3.1).
>
> This is a rewrite from zero. The old version (v1, written when the system was far smaller) is in
> the Git history (`git log -- SUCCESSION.md`). Facts the owner gave in v1 were kept, re-checked
> where the code can show them, and re-labelled with the legend below.

> **Names used in this file (owner's instruction, 5 Dec 2026):** **N** = Mohd Nazrin · **M** = Mervyn Low (Compliance Officer) ·
> the founder / owner is **Muhd Nazrullah** (written in full). Together they are "the three founders".

> **Where this file lives (from 6 Dec 2026):** this is its own **private** project, separate from the daily-operations code repository
> (`nazrullahroslan-droid/goldevolution`). File names such as `CLAUDE.md`, `OPEN-ITEMS.md`, `admin-guide.html` and the folders `supabase/`,
> `launch-kit/`, `tools/` that are mentioned below belong to **that** operations repository, not to this one.

## How to read the labels

| Label | Meaning |
|---|---|
| ✅ **Checked** | Verified in the code or repository on the date shown. Re-check if the code has changed since. |
| 🗣 **Owner said** | Stated by the owner (date given). Nobody has checked it. |
| 🔴 **OPEN** | Not known / not written down. The owner (or the named person) must answer before this runbook can be trusted. All 🔴 items are collected in **§12**. |
| ⚖️ **Lawyer** | A legal point. These go on the single **LAWYER VISIT** row in `OPEN-ITEMS.md`, not separate consultations. |

**Rule: a wrong instruction is worse than a missing one.** If something here is out of date, say so
and fix it; never guess.

## Who reads what

| Reader | Read | Skip |
|---|---|---|
| **Executor / family member / lawyer** (no technical background) | §1 → §2 → §3 → §4 → §10 | §6–§9 |
| **Business operator** (does the daily admin work) | §1, §4, §5, §7 | §6 |
| **Developer / technical successor** | §3, §6, §8, then `CLAUDE.md` in the repo root | — |

---

# 1. What the business is — and the one duty that matters most

Gold Evolution is an online platform (Singapore) where customers **buy and save physical gold**. Customers
pay; the company holds gold for them and records how many grams each one owns. Some customers hold gold
**in grams only**, some have **physical bars** allocated or delivered, some save **monthly**, some save
**for their children**, and there are **agents** who refer customers and earn commission.

> **Real people are owed real money and real gold.** Whoever takes over has one duty above all others:
> **customers must be able to get back the gold or money that belongs to them.** Everything else in this
> document serves that.

Customer-facing promises (these are public, so the successor must honour them): ✅ (Terms of Service, FAQ, `protect.html`)
- The gold held must be **at least the total grams in all customers' accounts** (1:1).
- Grams cannot be transferred between customers; a customer can hold, sell back, convert to a physical bar, or take delivery.
- If the company ever closes, it **stops new orders first, reconciles every customer's grams against the physical gold, and pays out** (see §9).

---

# 2. The first 48 hours (non-technical)

Do these **in order**. Do not delete anything. Do not make promises to customers you cannot verify.

1. **Do not panic.** The website, database and emails run on paid cloud services and keep running by themselves for a while.
2. **Get the keys.** Open the password vault and the recovery email inbox (§3.1). Everything else depends on these two. *(Today there is no vault: the owner's Google account is the key to every cloud service — see the readiness check below.)*
3. **Call the people in §3.2** — the other founders, the Compliance Officer (M) and, once one is retained, the lawyer (none today). The Compliance Officer must be told **before** anyone handles any customer's money (AML duties continue).
4. **Protect the physical gold.** Confirm it is where §4 says it is, and who holds the access. Do not move it.
5. **Stop taking new money if nobody can fulfil orders** (§7.4 — "pause new intake"). It is safer to stop intake than to accept money nobody will process.
6. **Keep the essential bills paid** (§3.3) — above all the **domain** (if it lapses, the website *and* email die).
7. **Tell no customer anything about the company's future** until the lawyer and the Compliance Officer agree the wording.
8. **Write down what you do and when** (date, time, what, who). This record protects you.

## Readiness check — if the owner were unavailable **tonight** (status 5 Dec 2026, from the owner's answers)

| Need | Could N and M do it today? |
|---|---|
| Approve orders, KYC, payouts in the **admin portal** | **Probably** — the founders share one admin password 🗣. 🔴 Not tested; a passkey tied to the owner's device may block sign-in. |
| Confirm a PayNow payment (Aspire) · move money | **Yes** — all three have bank access 🗣 |
| Open the **gold box** | **Not certain** — both keys are with the owner 🗣; one person may enter alone, but N and M need a key or Certis CISCO's help |
| Sign in to **Supabase, Netlify, GitHub, Namecheap, Resend, Anthropic, Stripe** | **No** — they all use the owner's Google sign-in; there is no password manager and no second owner added |
| Top up Anthropic credits, pay hosting and email bills | **No** — they are on the owner's personal card and email |
| Fix a bug, deploy, or **pause new orders** | **No** — needs the logins above, and there is no pause switch |
| Set a gold price if the feed fails | **Probably** — Daily Pricing console in the admin portal (see first row) |
| Restore from a backup | **No** — the only backup is inside the same Supabase account |
| Act legally for the company (bank, box, regulator) | **Unclear** — no founders' agreement, no wills, no lawyer ⚖️ |

**Bottom line:** day-to-day operations might continue for a few days; **nothing can be fixed, paid for or paused** until the Google-account and password-manager work in §12 B is done. That work comes first.

---

# 3. People, keys and bills

## 3.1 The keys 🔴

**Status (owner, 7 Dec 2026 🗣): a Bitwarden account has just been created (the owner's own). Nothing is stored in it yet; N and M are not members; 2-step verification, backup codes and Google Inactive Account Manager are not done yet.** The owner pays the plan with his own card and claims it monthly from the company account 🗣 (7 Dec 2026). So today **nobody except the owner can log in to the cloud services.**

> **Every cloud service was set up with "Sign in with Google" 🗣 (owner, 5 Dec 2026) — using the owner's *personal* Google account 🗣 (7 Dec 2026).** 🔴 Whether any service uses a different account (check myaccount.google.com/connections). So there are **no separate passwords** at those services — **the owner's Google account IS the key to the whole business.**
> If that one account is lost, locked or its owner unavailable, a successor is locked out of the domain, hosting, database, code and email-sending at once.
> **Protecting that Google account, and adding N and M as second owners / members at each service, is therefore the first technical-succession task (§12 B).**

What must exist before this section can be trusted (details and order in §12 B):
1. **A password manager** shared by the three founders, with the **emergency-access** feature switched on, and who holds it.
2. **Two-factor codes** that a successor can reach (the authenticator app on the owner's phone is a hidden single point of failure; a correct password alone will not be enough).
3. **A login table**: for each service, which email or Google account signs in, and whether 2-factor is on (§3.4).
4. **A recovery route** for the owner's Google account (Google "Inactive Account Manager") and phone.

> *Do NOT write passwords here.* Fill this in once the manager exists: manager name · who has emergency access · release delay · recovery email.

## 3.2 People and roles

**Who takes over each role** (owner's answers, 5 Dec 2026 🗣):

| Role | Holder(s) | Notes |
|---|---|---|
| Daily operations (orders, KYC, payouts) | **N and M** | Today the owner also does this. 🔴 Who does what day to day? |
| Technical work (code, Supabase, deploys) | **N** | The owner is the technical person **today** 🗣. N is the named successor. 🔴 Can N already log in to GitHub / Supabase / Netlify and deploy? See §12 D. |
| Compliance (AML, EDD, suspicion reports) | **M** (Compliance Officer) | |
| Custody of the physical gold | **N and M** | With the owner, the three founders may access the box 🗣 (§4.1). |
| Bank account | **N and M** | With the owner: "all three of us" 🗣. 🔴 Who can approve a transfer alone, and does anything need a second approver? |
| Accountant / bookkeeping | **M** | No outside accountant 🗣. |

> ⚠️ **Single-point risks seen in these answers** (not criticism — things to decide):
> 1. **The owner is the only person who can run the technical side today.** If the owner is unavailable and N has never deployed or fixed the system, nobody can. A handover (access, a walk-through, and a practice run) is the first technical task (§12 D).
> 2. **M holds compliance, bookkeeping, operations, custody and banking.** Fine while M is available; if M is not, compliance and the books both stop. Consider a named deputy for the Compliance Officer.
> 3. **Every role is held by the same three people.** A succession plan that only works while at least one of the three is able to act is not yet a plan for an event that affects two or three of them (e.g. an accident). This is a ⚖️ question (who can act for the company then?).

**Contacts**

| Who | Name | Phone / email |
|---|---|---|
| Founder / owner, technical person today | Muhd Nazrullah 🗣 | in vault 🔴 |
| Co-founder | **N** — Mohd Nazrin 🗣 | in vault 🔴 |
| Co-founder, Compliance Officer, accountant | **M** — Mervyn Low 🗣 | in vault 🔴 |
| **Lawyer on retainer** | **None** 🗣 (5 Dec 2026). The only legal input so far is a **legal opinion from Abdul Rahman Law Corporation** 🗣 (it cleared the single-level agent programme ✅ CLAUDE.md). | ⚖️ see §10 |
| Banks | **Aspire** (company account, used to pay Indigo) and **CIMB** 🗣 — **all three founders have access** (5 Dec 2026) | 🔴 which account holds customer money; relationship manager if any |
| Gold supplier — Indigo Precious Metals | Ryd Saleh 🗣 (5 Nov 2026) | in vault / on invoices |
| Gold supplier — Silver Bullion | 🔴 | 🔴 |
| Certis CISCO safe-deposit facility | 🔴 | 🔴 |

## 3.3 Bills that must not lapse

*Source: the owner's bills sheet of **5 Dec 2026** (built from his email receipts and Sept–Oct invoice sheets, 🗣 not independently checked), plus what the code shows (✅). Amounts are in US$ unless stated. Card details are **not** written here (last digits are on the sheet; the card itself is in the vault).*

> ⚠️ **Key risk (owner's own finding):** **every paid provider bill is charged to the owner's personal card and goes to his personal email.** The company reimburses him
> (Sept + Oct 2026 together = **S$275.29**; whether it has been repaid is **unconfirmed**). If the owner is unavailable, **these bills stop** unless a successor has the card and the logins.

| Service | What it does / what happens if it stops | Amount | Paid by | Due |
|---|---|---|---|---|
| **Namecheap** — domain `goldevolutionsg.com` | Website **and all email** stop. Hardest to recover. | 19.98 / year | Owner's personal card | **April 2027** (annual) |
| **Netlify** — hosts both sites (Pro plan from 15 Nov 2026) | Sites go offline | Usage credits, US$5 top-ups (US$10 auto top-up 15 Nov); Pro fee not yet seen 🔴 | Owner's personal card | No fixed date — as credits run out |
| **Supabase** — database, login, files, functions | **Everything** stops | ≈ 35 / month | Owner's personal card | ≈ 27th each month |
| **Resend** — sends emails | Receipts, alerts, one-time login codes fail | 20 / month (S$26.95 on 5 Dec) | Owner's personal card | 5th each month |
| **Anthropic API** — **runs live in the platform** ✅ (payment-proof reading, chat, accounting / marketing agents). **Topped up by the owner** 🗣 | When credits run out, **payment proofs stop auto-approving** (this happened 27–29 Nov 2026) and chat stops | Top-ups as needed (US$10.90 on 28 Nov) | Owner's personal card | **Prepaid — no date, so someone must watch the balance** |
| **Anthropic — Claude Pro** | Used to build and maintain the platform (not needed to run it) | 29.98 / month | Owner's Google Play payment method | ≈ 17th |
| **WAPI Sender Pro** — WhatsApp broadcast browser extension | Broadcast tool only | 9 / month | Owner's personal card | 11th each month (owner says he will cancel it himself; renews 11 Dec 2026 if not) |
| **Stripe** — customer card payments, monthly plans | Card payments fail | Per-transaction fees only | Deducted from Gold Evolution payouts | — |
| **GoldAPI.io** — live gold price | **Prices stop updating** (see §7.3) | **Free plan, 100 requests / month** — the cap was hit in **May and July 2026** | Nobody | — |
| **GitHub** — the code | No deploys; backup trigger stops | Free | Nobody | — |
| **Indigo Precious Metals** — gold purchases | — | Per purchase | Company **Aspire** account | As needed |
| **Meta WhatsApp Cloud API · Telegram bot · Cloudflare Turnstile · Singpass · fal.ai** ✅ (in the code) | Messaging / bot-check / sign-in / marketing images | **Free** 🗣 (owner, 5 Dec 2026). *Re-check on each billing page: Meta can charge for some business-started WhatsApp messages and fal.ai normally charges per image.* | Nobody | — |

**A month at a glance:** 5th Resend · 11th WAPI Sender · ≈17th Claude Pro · ≈27th Supabase · no date: Netlify credits, **Anthropic credits**, GoldAPI cap · **April 2027: domain**.

> **Correction to the owner's sheet.** The sheet says the Anthropic API "does not run on the live site at runtime". The code says it does: `screen-payment-proof`, `chat`, `read-bank-screenshots`, `read-bar-prices`,
> `accounting-agent`, `admin-ask`, `marketing-agent`, `generate-article` and `generate-carousel` all read `ANTHROPIC_API_KEY`, and the 27–29 Nov outage came from empty credits. Treat it as a **live dependency**.
>
> **GoldAPI risk (code, not on the sheet):** the price job runs 3× a day on weekdays (≈ 65 calls a month) and the Stripe webhook also calls GoldAPI directly, so the free 100-call cap is reachable (it already was, twice).
> If the cap is hit the price feed can stop — which is a customer-money risk (§7.3). Moving to a paid plan, or reducing calls, is a decision for the owner.

**Still to confirm (from the sheet):** Netlify's Pro fee · whether the S$275.29 has been reimbursed · whether the WAPI Sender cancellation went through before 11 Dec · whether to leave the GoldAPI free plan.

## 3.4 Login table  🔴
For each service in §3.3 fill in: **how you sign in** (email + password / "Sign in with Google" / GitHub) · **which email or Google account** · **2-factor on? (where are the codes)** · **can a second person be added as owner / admin?**
Do this in the password manager, not here; keep only the **method** here (never the password).

| Service | Signs in with | 2-factor | Second owner added? |
|---|---|---|---|
| Namecheap · Netlify · Supabase · Stripe · Resend · Anthropic · GoldAPI · GitHub · Meta WhatsApp · Telegram · Cloudflare · Singpass · fal.ai | **"Sign in with Google"** 🗣 (owner, 5 Dec 2026: "all of them") — which Google account: **the owner's personal Google account** 🗣 (7 Dec 2026) | 🔴 on the Google account? where are the codes? | 🔴 none yet |
| *Seen on the owner's Google "connections" page, 7 Dec 2026 🗣 (company-related only):* **Netlify · GitHub · Cloudflare · Resend · Stripe · Anthropic ("Claude")** — each signs in with the owner's personal Google account. **GitHub's 2-step was switched on 7 Dec 2026 using Google Authenticator on the owner's phone** 🗣 (account email = the S1 Google account) — ⚠️ codes live only on that phone until moved/backed up; GitHub's recovery codes are downloaded, to be printed (the downloaded file to be deleted) and **added to the sealed envelopes held by N and M** 🗣 (7 Dec 2026). **Supabase signs in with GitHub** 🗣 (7 Dec 2026), and GitHub signs in with the owner's Google account — so the chain is Google → GitHub → Supabase; GitHub is a second key to protect. **Namecheap signs in with a username and password, not Google** 🗣 (7 Dec 2026; the username goes in the vault, not here). **GoldAPI: "Sign in with Google"** 🗣 (7 Dec 2026) — using the **same Google account as S1** 🗣 (7 Dec 2026; it was just missing from the pasted connections list). **fal.ai: "Sign in with Google", same account as S1** 🗣 (7 Dec 2026). **Meta WhatsApp Cloud API (Meta for Developers / Meta Business): Facebook login, not Google** 🗣 (7 Dec 2026) — a separate key to protect; it is the **owner's personal Facebook account** 🗣 (7 Dec 2026); **2-step is now ON, by text message to the owner's long-term number** 🗣 (7 Dec 2026; was off before). Weak point: the number; an authenticator app stored in the vault is the later upgrade. ⚠️ **Namecheap's password is only in the owner's head** 🗣 (7 Dec 2026): nobody else can reach the domain (renews April 2027) — to go into the vault. **Namecheap's 2-step is on; the code is emailed to one of the owner's Gmail addresses** 🗣 (7 Dec 2026; address not written here). That inbox is **the same Google account protected in S1** 🗣 (7 Dec 2026) — so S1 also covers Namecheap's 2-step code. The list also has many personal apps (not recorded here); 🔴 whether Wise, Notion, OpenAI, Canva, Zoom are company accounts. | — | — | — |
| Aspire · CIMB (banks) | 🔴 (bank logins; all three founders have access 🗣) | 🔴 | n/a |
| Indigo (supplier portal / account) · Certis CISCO | 🔴 | 🔴 | n/a |

---

# 4. The money and the gold  *(the most important section — no code covers it)*

Facts marked 🗣 were stated by the owner (mostly 5 Nov 2026) and **have not been checked**. Never write box numbers, access codes
or account numbers here; write *where to find them* and *who to ask*.

## 4.1 Where the gold is

| Question | Answer |
|---|---|
| Customers' physical gold | A **Certis CISCO safe-deposit box in Gold Evolution Pte Ltd's name**, held as custodian for the customers who own it 🗣 (Terms §6). Contract and box details are in the **home office at the owner's residence** 🗣. 🔴 Where the contract and box number are kept besides the home office (vault entry name for any digital copy). *Never write the box number here.* |
| Savings-programme gold | Held in **Gold Evolution's account in the Indigo Gram Savings Programme**, operated by Indigo Precious Metals Pte Ltd ✅ (Terms). The account is held under the **company's Gmail account** (the "goldevolution" Gmail) 🗣, and **all three founders may give Indigo instructions** 🗣 (5 Dec 2026). 🔴 Who has the password / 2-step codes for that Gmail account, and is it the same Google account the services use (§3.1)? If it is a different one it needs the same protection (backup codes, Inactive Account Manager, N and M as recovery). |
| Who may access the box | **All three founders (the owner, N and M) can access it, and any one of them can go alone** 🗣 (owner, 5 Dec 2026). **The key is held by the owner** 🗣. Single-founder access is also an internal-control point: nothing stops one person removing gold alone. **There is a spare key, but BOTH keys are with the owner** 🗣 (5 Dec 2026) — so a lost bag, or the owner's death, loses both. 🔴 Move one key to N or M (or another safe place known to them); the owner decides. If both keys are lost or unreachable or the owner is unavailable, N and M may not be able to open the box — 🔴 ask Certis CISCO what it requires (a second key, a replacement, or a letter from the company). ⚖️ Authority of N and M to act for the company at the facility if the owner dies. |
| Insurance | **None** 🗣 (owner, 5 Dec 2026): no insurance on the gold in the box, on bars in delivery by the founders, or on the premises. ✅ The public site does **not** claim the gold is insured (it says gold is **not** covered by SDIC deposit insurance), so there is no misleading statement — but customers' gold is **unprotected against theft, fire or loss** beyond whatever Certis CISCO's own contract provides. 🔴 Ask Certis CISCO what its liability is for the box contents. 🔴 Owner / ⚖️: whether to buy cover (custody + transit) and what the lawyer says about the duty of a custodian. |
| Cash | **Aspire** and **CIMB** accounts 🗣; all three founders have access. 🔴 Which holds customers' money vs. operating cash; who can approve transfers alone; any daily limit. |

## 4.2 The rule that must always hold ✅

**Gold on hand ≥ total grams recorded in all customers' accounts.** The admin dashboard shows **Gold Backing** (must be ≥ 1.00×),
*Gold Under Management* and *Cash Payout Coverage*. The app refuses a savings purchase that would take customers' grams above the gold held.

If the ratio is **below 1.00×** the operator must stop new intake (§7.4) and tell the Compliance Officer the same day.

## 4.3 Monthly count 🗣 / ✅

The box is **counted against the records every month** 🗣. **Two of the three founders go to the facility and certify the count** 🗣, and the result is recorded in the admin portal ✅ (Accounting → table `gold_stock_counts`, append-only: date, location, grams counted, note, *counted by* as free text; a wrong entry is corrected by a newer one).
**What the portal does NOT hold ✅:** no photo, no scanned sheet and no signature — the "counted by" box is typed text. So the **portal is the only record** of a count; there is no separate signed sheet (owner, 5 Dec 2026 🗣: "I think we have it in the admin portal"). 🔴 Decide whether to also keep a signed paper or photo (a successor or auditor will ask), and agree to type **both** counters' names every time.
**No independent audit yet** 🗣 (stated on the website) — 🔴 / ⚖️ consider one.

## 4.4 Buying gold

- **Supplier for bars and savings gold: Indigo Precious Metals Pte Ltd** 🗣. Indigo invoices its list price; Gold Evolution pays the **same day, by bank transfer** 🗣.
- **Second supplier: Silver Bullion Pte Ltd** 🗣 — used when Indigo is out of stock; pays immediately at its website price.
- **Savings gold:** the **three founders decide together**; it is bought through Indigo and paid from the company bank account 🗣. **When to buy depends on the inventory level** 🗣 (owner, 5 Dec 2026). 🔴 For the SOP, write the actual rule: the level (in grams of headroom or Gold Backing ratio) at which you buy, and how many grams.
- **Physical bars are pre-orders:** no finished-bar stock is held 🗣. When a customer pays, the order goes to Indigo immediately; the admin marks it
  **Procured** (Buy Orders → Procurement Queue → Mark Procured), then it is delivered or collected.
- **Pricing drift risk ✅ (code):** bar prices are recalculated at each spot update (09:00, 13:00, 17:00 SGT on weekdays) from a stored **supplier-premium %** per bar.
  **The system does not read Indigo's price list**, so someone must keep each bar's premium % in step with Indigo's list, or the margin drifts.
  The owner says it has not been checked regularly 🗣. **Recommended:** check it at each monthly count.

## 4.5 Delivery and collection 🗣 / ✅

Delivery is **by the founders in person** (3–5 business days; no courier) or **self-collection from the Simei office**, by appointment, **account holder only**,
ID checked and recorded with *Mark collected* ✅. **The owner packs the bars** 🗣 (5 Dec 2026). **Nothing is insured in transit** 🗣 (see the Insurance row, §4.1). 🔴 Who packs and delivers if the owner is unavailable (N or M) — they need the steps (SOP).

## 4.6 The database's side of the truth ✅

`transactions` is the **source of truth for balances**. `customer_allocations` tracks which bar holds which grams
(`grams_allocated − grams_delivered − grams_sold_back` = net held). They can drift; **transactions win**. The fix for a drifted counter is the **🔄 Sync Allocated** button
(see `CLAUDE.md`, pitfall 10). These are reconciled against the real bars monthly (§4.3).

---

# 5. What has to be done, and how often  *(the SOP index)*

Each row is a procedure. **Status**: 📄 written (a guide exists) · 🔴 not written. Every 🔴 row is a to-do for the SOP project: one numbered
procedure per row — *purpose, who, how often, steps, "done" looks like, what if it goes wrong, who to call*.

## Daily

| # | Procedure | Where it is written | Status |
|---|---|---|---|
| D1 | Check and approve incoming orders; confirm each PayNow payment really arrived in the bank before approving. **Done by the owner today, including on holiday** 🗣; N and M can help 🗣. **N and M do NOT have their own admin logins — the three founders share one password** 🗣 (5 Dec 2026): see the shared-login risk in §6. **To confirm a PayNow payment the owner checks the Aspire account** 🗣 (**SOP final 7 Dec 2026:** `sops/D1-confirm-paynow-payment.md`; N/M practice run pending). ✅ **Code fact (6 Dec 2026):** PayNow orders that pass the AI screen are approved and allocated *before* anyone checks the bank; the 🏦 Bank Check page that ticks them off was hidden on 22 Oct 2026. 🗣 7 Dec 2026: owner checks Aspire only for orders needing review; a **daily balance check** (owner, or N/M 🗣 7 Dec 2026) — portal estimate vs bank balances, reason written for any difference — covers the rest (totals only, not per order). | `admin-guide.html` (orders); bank check 🔴 | 🔴 partly |
| D2 | Handle payment proofs the AI did **not** auto-approve (and notice if *all* are failing — credits ran out) | `admin-guide.html` | 🔴 partly |
| D3 | KYC review of new customers | `admin-guide.html` | 📄 |
| D4 | Process sell-backs / withdrawals and pay out | `admin-guide.html` | 📄 |
| D5 | Watch the Gold Backing ratio and Cash Payout Coverage on the dashboard | — | 🔴 |
| D6 | Answer customer messages (WhatsApp / chat / email) | — | 🔴 |

## Weekly / monthly

| # | Procedure | Status |
|---|---|---|
| M1 | **Monthly gold count** at the facility, two founders, recorded in the portal (§4.3) | 🔴 |
| M2 | Check bar supplier-premium % against Indigo's list (§4.4) | 🔴 |
| M3 | Agent commission cycle and payouts | 📄 (`admin-guide.html`) |
| M4 | AML: handle every transaction ≥ S$20,000 (auto-listed in `aml_reports`) and any suspicion report | 🔴 (see AML policy, §10) |
| M5 | Enhanced Due Diligence reviews and their next-review dates | 📄 (admin form built 4 Dec 2026; wording approved by M per the owner 5 Dec 2026 — the code flag is still off) |
| M6 | Top up API credits (Anthropic) and check all service bills (§3.3) | 🔴 |
| M7 | Check the nightly backup ran (§8.3) | 🔴 |
| M8 | Accounting / bookkeeping, month-end | 🔴 |

## One-time set-up

| # | Procedure | Where it is written | Status |
|---|---|---|---|
| S1 | Protect the owner's Google account (2-step, passkey, backup codes with N and M, Inactive Account Manager) | `sops/S1-protect-owner-google-account.md` | ✅ written 7 Dec 2026; 🔴 not yet carried out |

## Yearly / occasional

| # | Procedure | Status |
|---|---|---|
| Y1 | Renew the domain (Namecheap) — **April 2027** (§3.3) | 🔴 |
| Y2 | Review this runbook (every 6 months) and test the emergency access to the vault | 🔴 |
| Y3 | Annual EDD refresh; review AML policy; staff training | 🔴 |
| Y4 | Insurance (premises, box, in transit) | 🔴 |
| Y5 | **Renew the PSPM regulated-dealer registration before it ends on 4 Nov 2027** (§10). 🔴 Check the Registry's renewal window and start early. | 🔴 |

---

# 6. System map (developer)

Two static web portals (plain HTML + JS) over one Supabase project.

| Piece | Where | Notes |
|---|---|---|
| **Customer portal** ✅ | GitHub branch `main` → Netlify → `goldevolutionsg.com` | `index.html` + `app.js` |
| **Admin portal** ✅ | GitHub branch `admin` → Netlify → `admin.goldevolutionsg.com` | `index.html` + `admin.js`; step-up login / passkeys |
| **Database, Auth, Storage** ✅ | Supabase project `znbbnjzhbwkozgtvkbtr` | Postgres with Row-Level Security; buckets include `invoices` and `backups` |
| **Server functions** ✅ | `supabase/functions/` (58 edge functions, Deno) | See `CLAUDE.md`; deploy via GitHub Action `deploy-functions.yml` or `supabase functions deploy <name>` |
| **Scheduled jobs** ✅ | `pg_cron` inside Supabase (7 migrations create them: auto-pricing, stuck-order sweep, sign-up sweep, birthday vouchers, daily poster, price alerts, Singpass wipe) | After any Supabase project change, confirm the schedules still exist |
| **Payments** ✅ | Stripe (cards, monthly plans, webhook) and PayNow (screenshot + AI + admin) | |
| **AI** ✅ | Anthropic API: payment-proof reading (`screen-payment-proof`), chat, accounting and marketing agents. KYC AI is **off** (manual only). | Needs prepaid credits (§3.3) |
| **Messaging** ✅ | Resend (email), WhatsApp Cloud API, Telegram bot | |
| **Prices** ✅ | GoldAPI.io via `refresh-gold-price` | §7.3 |
| **Mirror rule** ✅ | `supabase/` (migrations + functions) must be **identical on `main` and `admin`** | `bash scripts/check-supabase-mirror.sh` |
| **Secrets** ✅ | Netlify env vars (build-time keys) and Supabase function secrets — never in Git | Names only: `SUPABASE_SERVICE_ROLE_KEY`, `RESEND_API_KEY`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `ANTHROPIC_API_KEY`, `GOLD_API_KEY`, `WHATSAPP_*`, `TELEGRAM_*`, `TURNSTILE_SECRET_KEY`, `CRON_SECRET`, `FAL_KEY` |

> ⚠️ **Shared admin login (owner, 5 Dec 2026 🗣): N and M have no admin account of their own; the three founders share one password.** Risks: (1) the audit trail (`admin_logs`, "by" stamps, the EDD and AML records) cannot show **which person** did something — a problem for compliance, and for any dispute; (2) one leaked or forgotten password locks or exposes all three; (3) the step-up / passkey login (✅ built) is tied to the device it was enrolled on, so a successor may be unable to sign in at all; (4) if one founder leaves, the only fix is to change the password for everyone. **Fix when the build phase starts:** one admin account per founder (`app_metadata.role = 'admin'`, each with their own passkey) and retire the shared password.

**The authoritative, always-current engineering rules are in `CLAUDE.md`** (RLS pitfalls, reference-number system, balance logic, payment-status
rules, pitfalls list). A developer must read it in full before changing anything. The customer and admin guides (`guide.html`, `admin-guide.html`)
must be updated in the same change as any user-visible behaviour (standing rule).

**Keep this runbook OUT of the operations repository ✅:** that repository is built and published by Netlify (it strips `*.md` files, but the repository itself is the deployed code). This runbook names people, shareholdings and security gaps, so it lives only here, in a private project. Never copy it back, and never paste secrets into it.

---

# 7. When things go wrong (break-glass)

## 7.1 Website down
1. Is the domain expired? → Namecheap (§3.3). 2. Is Netlify up and the last deploy green? 3. Is Supabase up (status page)? 4. Are the Supabase and Netlify bills paid?

## 7.2 Payment proofs are not auto-approving
Every screenshot goes to manual review and the order note says `ai_screen:FAIL(none)`. **First suspect: Anthropic credits ran out** (happened 27–29 Nov 2026).
Top up credits; the existing orders still need manual approval. Do not approve without confirming the money in the bank.

## 7.3 Prices are stale or wrong
`refresh-gold-price` runs from the schedule (09:00, 13:00, 17:00 SGT on weekdays) and uses GoldAPI.io. If prices stop moving, check the API key and quota (the free 100-call cap was hit in May and July 2026, §3.3).
**If the feed is down, the owner sets the price by hand** 🗣 in the admin portal's **Daily Pricing** console ✅ (Buy and Sell prices; "Revert" returns to the previous set).
Rules: set prices from a trusted live source, never leave a stale price on, and tell the other two founders when you override. 🔴 Which source do you use for a manual price, who may set it, and is a second person required to approve?

## 7.4 Pause new intake  🔴
**There is no documented switch** 🗣 (owner, 5 Dec 2026), and a search of the customer app (`app.js`) and the admin portal (`admin.js`) on 5 Dec 2026 found no pause / maintenance flag — only per-feature test switches. Today a developer would have to disable buy / subscribe in the code (`main`) and post a notice, without touching customer data — slow, and only N (technical successor) or the owner could do it.
🔴 **Proposed fix:** a one-click **"Pause new orders"** switch in the admin portal, enforced by the server (`create-order`, the subscription functions) and shown to customers as a banner, with a log of who flipped it. This is a code change on both branches (and needs its guides updated); it has **not** been built yet. Until it exists, write down here exactly how to stop intake.

## 7.5 A customer's balance looks wrong
Trust the `transactions` table; do not "fix" by editing `customer_allocations`. Read the pitfalls in `CLAUDE.md` first. Any correction must be an audited admin action.

## 7.6 Lost access to the vault or the email recovery inbox
🔴 Document the recovery route for each critical account (Namecheap, Supabase, Netlify, GitHub, bank).

---

# 8. Operating the system (developer)

## 8.1 Branches and deploys ✅
`main` = customer portal, `admin` = admin portal. **Never push admin changes to `main` or the reverse.** Netlify builds on push; `build.sh` injects keys
and cache-busts the scripts. Database changes are SQL migrations in `supabase/migrations/` (run in the Supabase SQL editor; **add every migration to both branches**);
after DDL run `SELECT pg_notify('pgrst','reload schema');`.

## 8.2 Tests ✅
Browser tests are in `tools/tests/` (`bash tools/tests/run-all.sh` on the `admin` branch runs the whole suite); SQL checks sit next to each feature. 🔴 Who keeps these running.

## 8.3 Backups ✅ / 🔴
A GitHub Action (`daily-backup.yml`) calls the `daily-backup` function every night; it writes a **JSON export of ~45 tables** (customers, transactions, allocations, inventory,
invoices, AML reports, KYC records, settings…) to the Supabase `backups` storage bucket and fails visibly on errors.
**Limits:** it does **not** cover login accounts (`auth` users) or the files in storage (KYC images, invoices, payment proofs) — those depend on Supabase's own project backups.
**The backup sits in the same Supabase project as the data.** **There is NO off-site copy** 🗣 (owner, 5 Dec 2026: he does not download one). If the Supabase account itself is lost, so is the backup. 🔴 Decide who keeps a copy, how often, and where; the data contains customers' personal data and KYC, so it must be **encrypted** and not put in a public place or in the code repository.

## 8.4 Supabase CLI ✅
`supabase link --project-ref znbbnjzhbwkozgtvkbtr` with a personal access token from the dashboard. 🔴 Whose token, and where the replacement is kept.

## 8.5 Known limits (fine today, will need work at scale) ✅
- Several admin lists load up to **1,000 rows** and paginate in the browser; switch to server-side paging before a table nears that.
- Customer balances are summed in the browser; move server-side if one customer's history becomes huge.
- Emails are best-effort and rate-limited (Resend ≈ 2/s); consider a queue at volume.
- Abandoned orders clear ~3–4 h after creation by the hourly sweep (`sweep-stuck-orders`); check the schedule after any Supabase change.

---

# 9. Orderly wind-down

If nobody will continue the business, **return what customers are owed, in this order**. *(Public promise: stop new orders first, reconcile, then pay out.)*

1. **Freeze intake** (§7.4).
2. **Snapshot the ledger:** export `transactions` and `customer_allocations`; compute every customer's net grams and cash owed.
3. **Reconcile** against the physical gold (§4) and the cash reserve; the Compliance Officer signs off the figures.
4. **Tell customers** (email / WhatsApp) how and when they will be paid. ⚖️ Wording and timing from the lawyer.
5. **Pay out** gold or cash value, one customer at a time, recording each payout.
6. **Cancel Stripe subscriptions** so no one is charged again; stop agent commissions (settle what is owed).
7. **Settle bills, then close services** (Stripe, Resend, Anthropic, Supabase, Netlify). **Keep the domain until last** so email works during payouts.
8. **Keep records** for the legally required period (§10).

🔴 **OPEN:** cash-reserve location, who may disburse, and what happens if customers are owed more than the gold and cash on hand (⚖️ order of claims — owner already has a customer question about insolvency priority on the lawyer list).

---

# 10. Legal, regulatory and compliance  *(lawyer, not this file)*

An AI-written runbook cannot give legal advice. A successor **must** involve the lawyer and the Compliance Officer. Known areas (Singapore):

- **Precious Stones and Precious Metals Dealers (PSPM) regime** — registration, customer due diligence, suspicious-transaction reporting, record retention. ⚖️
- **MAS** — whether the savings product is regulated depends on its legal characterisation. ⚖️
- **Company and estate** — who owns the shares, who is a director, who may act for the company after the founder, and what the will says. ⚖️ **Biggest succession gap.**
- **Data protection (PDPA)** — the database holds customers' personal data; it must be handled and eventually disposed of lawfully. ⚖️
- **Shariah** — the product is positioned as Shariah-aware; a scholar's review is in progress (see `launch-kit/shariah/`). Do not change the structure without the scholar.

**Policies that already exist** (find them in the repo / launch kit; the Compliance Officer owns them): AML/CFT policy (§4.1 the S$20,000 point — **decided by the Compliance Officer on or before 5 Dec 2026, details not yet recorded**; §5.1 PEP, §5.2 other EDD,
§7 suspicion path), EDD request-message drafts (`launch-kit/compliance/`), agent agreement, Terms of Service, Privacy Policy.

**Every unresolved legal question belongs on the one LAWYER VISIT row in `OPEN-ITEMS.md`** — the owner wants **one** paid visit, not several.

> **Shareholding (owner, 5 Dec 2026 🗣):** Muhd Nazrullah **40%**, N **30%**, M **30%**. No one holds a majority alone; any two of the three can pass a simple majority.
> ⚖️ What the shares and decisions do if the 40% holder dies or cannot act (the shares would sit in the estate) — the lawyer must answer this.
>
> **Where things stand (owner, 5 Dec 2026 🗣):** there is **no written agreement between the three founders**, **no will yet**, and **no lawyer on retainer** (only the
> Abdul Rahman Law Corporation legal opinion). So today **nothing in writing** says who owns or may control the company if one founder dies or cannot act.
> This is the largest succession gap and goes on the LAWYER VISIT row (founders' / shareholders' agreement; wills and how company shares pass; who may act for the company and sign for the bank
> and for access to the box; a lasting power of attorney if appropriate). An Islamic estate-planning briefing already exists in `launch-kit/estate/` and can be used for that visit.
>
> **Regulatory registration ✅ (certificate in the repo, `cert-minlaw-2026.jpg`):** Gold Evolution Pte. Ltd. is a **registered regulated dealer** under the
> Precious Stones and Precious Metals (Prevention of Money Laundering, Terrorism Financing and Proliferation Financing) Act 2019, registered by the **Registrar of Regulated Dealers, Ministry of Law**
> (owner confirmed 5 Dec 2026 🗣). **Valid from 5 November 2026 until 4 November 2027, unless earlier suspended or cancelled** — it must be **renewed before it ends**. Conditions are in Annex A of the certificate.
> This registration is **not** a MinLaw endorsement of the business (the certificate itself says so) — never imply otherwise to customers.
> 🔴 Where Annex A and the renewal paperwork are kept; whose name the registration account is under; who is the contact person at the Registry; who is named on the registration if the owner is unavailable.
>
> **AML decisions 🗣 (owner, 5 Dec 2026):** the Compliance Officer **has decided** the open S$20,000 point in AML policy §4.1 — 🔴 *what he decided is not yet written into this file or the app notes; the owner will say.* He has **approved** the customer-message wording (EDD templates) — 🔴 the code flag `EDD_TEMPLATES_APPROVED` is **still `false`**, so the admin form still shows the "draft" banner; flip it when the owner says (also confirm the Malay proof-read and the tipping-off questions on the lawyer list).
>
> **Company ✅ (public Terms):** Gold Evolution Pte. Ltd., **UEN 202443296N**. 🔴 Registered address; company secretary / ACRA filing contact; who files the annual return and accounts, and when (ACRA / IRAS dates).

---

# 11. Keeping this document alive

- **Owner:** 🔴 name. **Review:** every 6 months, and after any major system or business change. **Last reviewed:** 🔴 date — by 🔴 name.
- When something changes in the system (new service, new bill, new person), update §3 / §6 **in the same change**.
- Test it: once a year, ask someone who was not involved to follow §2 using only this file and the vault. Fix whatever they could not do.
- The SOPs listed in §5 will live as separate files next to this one once written; this file stays the front door.

---

# 12. OPEN list — everything the owner must answer

*(Collected from the 🔴 marks above. Work through these in order; each answer turns a 🔴 into 🗣.)*

**A. People & authority — ANSWERED 5 Dec 2026**
1. ✅ Roles: operations N + M · technical N · compliance M · custody N + M · bank N + M. 🔴 Still: a **backup for M** as Compliance Officer; a handover for N on the technical side.
2. ✅ No lawyer on retainer (Abdul Rahman Law Corporation opinion only); accountant = M; technical person = the owner; banks = Aspire and CIMB, all three have access.
3. ✅ **No written founders' agreement.** ✅ Shares: owner 40% · N 30% · M 30%. ⚖️ lawyer visit.
4. ✅ **No will yet.** ⚖️ lawyer visit.

**B. Keys & bills — ANSWERED 5 Dec 2026 (actions remain)**
5. ✅ **Bitwarden account created 7 Dec 2026 🗣** (owner's own; not yet shared; nothing stored). Paid with the owner's card, claimed monthly from the company 🗣. 🔴 Still: a shared organization with N and M, emergency access on, then the logins stored (§3.1).
6. ✅ Who pays / when due: from the owner's bills sheet (§3.3). ✅ The five extra services (WhatsApp Cloud API, Telegram, Turnstile, Singpass, fal.ai) are free 🗣. 🔴 Still: Netlify Pro fee; whether S$275.29 was reimbursed; **decide whether the company, not the owner personally, should hold the card.**
7. ✅ **Every service uses "Sign in with Google" 🗣** → the owner's Google account is the single key. 🔴 Actions: (a) turn on Google 2-step verification with a passkey / security key and print the backup codes; (b) set up Google **Inactive Account Manager** naming N and/or M; (c) add N and M as **owner / member** at Supabase, Netlify, GitHub, Stripe, Resend, Anthropic, Namecheap (where the service allows it); (d) record how to recover the Google account if the phone is lost.

**C. Gold & cash — ANSWERED 5 Dec 2026 (actions remain)**
8. ✅ All three may access; **one person can go alone**; **both keys are with the owner** 🗣; **no insurance** 🗣. 🔴 Move one key to N or M; Certis CISCO's rules if keys are lost; contract location (home office 🗣); insurance decision; should a **two-person rule** apply to *removing* gold?
9. ✅ Indigo account is under the company Gmail; all three may instruct it 🗣. 🔴 Who holds that Gmail's password and 2-step codes; is it the same Google account as in §3.1?
10. ✅ Bought depending on inventory level; the three decide together 🗣. 🔴 The actual trigger level and size; who decides if the founders disagree?
11. ✅ The owner packs; no insurance in transit 🗣. 🔴 Who packs and delivers when the owner is unavailable?
12. ✅ Banks are Aspire and CIMB; all three founders have access 🗣. 🔴 Who can approve a transfer alone; which account holds customers' money; cash-reserve location; any limits.
13. ✅ No independent audit yet 🗣. 🔴 Should there be? Signed count sheets: not kept — the portal record is all there is (§4.3).
14. ✅ Set by hand in the admin portal's Daily Pricing console 🗣. 🔴 Which source for the number; who may set it; second approver?

**D. System & operations — ANSWERED 5 Dec 2026 (builds later)**
15. ✅ No pause switch exists (confirmed in the code). 🔴 Build the one-click switch (§7.4)?
16. ✅ No off-site backup 🗣. 🔴 Who keeps an encrypted copy, how often, where (§8.3)?
17. ✅ The owner does it, even on holiday; N and M can help 🗣. ✅ **No individual admin accounts — one shared password** 🗣 (build later, §6). ✅ PayNow is confirmed in the **Aspire** account 🗣. 🗣 7 Dec 2026: Aspire → Transactions (item + amount only). Auto-approved orders are covered by the daily balance check 🗣 7 Dec 2026. SOP D1 final. See `sops/D1-confirm-paynow-payment.md`.
18. ✅ The owner tops up Anthropic credits 🗣. 🔴 When is the balance checked, and who does it if he is away?

**E. Compliance & legal — ANSWERED 5 Dec 2026**
19. ✅ **Registered regulated dealer (Ministry of Law, PSPM Act 2019)**, valid 5 Nov 2026 – **4 Nov 2027** (§10). 🔴 Renewal window and paperwork location.
20. ✅ The Compliance Officer has **decided** the S$20,000 point and **approved** the customer-message wording 🗣. 🔴 Tell me **what** was decided (so the policy, the app notes and this file match); say when to set `EDD_TEMPLATES_APPROVED=true`.
21. Everything marked ⚖️ — add to the single LAWYER VISIT row (done for the founders' agreement, wills, authority to act; keep adding).

_Last reviewed: 🔴 (date) — by 🔴 (name)._
