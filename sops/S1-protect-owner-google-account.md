# S1 — Protect the owner's Google account (one-time set-up)

**Status: FINAL (content) — 7 Dec 2026. Steps 1–7 done by the owner on 7 Dec 2026 🗣 (his word; not checked by Claude). Step 8 (passkey test) passed 7 Dec 2026 🗣. Step 9 (tell N and M) still to do. Extra, owner's own addition: N and M are also added as Google *recovery contacts* 🗣.**

| | |
|---|---|
| **Purpose** | The owner's personal Google account is the key to every cloud service ("Sign in with Google") 🗣 5 and 7 Dec 2026. This makes it hard to lose, hard to break into, and recoverable by N and M. |
| **Who does it** | The owner, on his own phone and computer · N and M each receive a sealed envelope (step 5) |
| **How often / trigger** | Once, now. Then: after any use of a backup code (step 5), and every 6 months (SUCCESSION Y2) |
| **Access needed** | The owner's personal Google account · his phone · a printer |
| **Last tested / by** | Passkey test: owner, 7 Dec 2026 🗣. Backup codes never tested (by design). |
| **Facts it relies on** | Owner, 7 Dec 2026: no keys bought, nothing done yet; backup codes on paper, a sealed envelope each for N and M; N and M both named in Inactive Account Manager, receive **everything**, after **3 months** (Google's minimum, checked by the owner on the Google page); phone number is long-term; the recovery email is another Google account of the owner. Google Help pages (read 7 Dec 2026): [backup codes](https://support.google.com/accounts/answer/1187538), [Inactive Account Manager](https://support.google.com/accounts/answer/3036546), [connections list](https://support.google.com/accounts/answer/13533235). Menu names can change: follow the screen, not this wording. |

## Before you start
- Sign in at **myaccount.google.com** with the personal Google account, on your own computer.
- Have your phone and a printer ready.
- Do **not** write any code, password or phone number into this file, chat or email.

## Steps
1. ☑ (owner, 7 Dec 2026 🗣) **Turn on 2-Step Verification** (Security → 2-Step Verification).
2. ☑ (owner, 7 Dec 2026 🗣) **Add a passkey on your phone** (Security → Passkeys): it signs you in with fingerprint, face or screen lock. No physical security key 🗣 7 Dec 2026.
3. ☑ (owner, 7 Dec 2026 🗣) **Check recovery details** (Security): the recovery **phone** is the long-term number 🗣; the recovery **email** is your other Google account 🗣. Check both still work.
4. ☑ (owner, 7 Dec 2026 🗣) **Make the backup codes** (Security → 2-Step Verification → Backup codes): get a set of 10. **Creating a new set cancels the old one** ✅ (Google Help). Print the page **twice**. Do not save the codes in Bitwarden or on a computer: the vault must not depend on the account it protects.
5. ☑ (owner, 7 Dec 2026 🗣) **Two sealed envelopes**, each holding one printed copy, labelled "Gold Evolution — Google account backup codes. Emergency only." Give **one to N and one to M** 🗣 7 Dec 2026. Each code works once ✅. When any code is used, make a **new set** (step 4) and replace **both** envelopes.
6. ☑ (owner, 7 Dec 2026 🗣) **Inactive Account Manager** (myaccount.google.com/inactive): timeout **3 months** (shortest Google offers 🗣); contacts **N and M**; share **everything** 🗣 7 Dec 2026; write a short message to them (plain, true: that this is the owner's account and they are named as trusted contacts). Each contact has to verify with a phone number before downloading ✅ (Google Help), so Google may ask for their phone numbers: follow the screen.
7. ☑ (owner, 7 Dec 2026 🗣) **List the services that use this account:** myaccount.google.com/connections → copy the list of services into the vault later, and fill the Google row of `SUCCESSION.md` §3.4 (service names only).
8. ☑ (owner, 7 Dec 2026 🗣: worked) **Test:** on another browser (private window), sign in with the passkey. Do **not** test a backup code (it is used up).
9. ☐ Tell N and M, face to face, what the envelope is for and that it must be kept sealed and safe.

## "Done" looks like
- 2-Step Verification on; a passkey works; recovery phone and email checked.
- Two sealed envelopes held by N and M; none kept with the owner's laptop or in the vault.
- Inactive Account Manager shows N and M, 3 months, everything.
- `STATUS.md` action 1 ticked, with the date.

## If it goes wrong
| Symptom | What to do | Who |
|---|---|---|
| Owner's phone lost or new phone | Sign in with a passkey on another device, or a backup code; set up the passkey on the new phone; if a code was used, make a new set and replace both envelopes | Owner |
| Owner locked out and no device works | N or M opens the envelope, uses one code, signs in, then makes a new set and replaces both envelopes | N or M |
| An envelope is opened or lost | Make a new set at once (it cancels all old codes) and issue new envelopes | Owner |
| Owner unavailable for 3 months | Google sends N and M the data after the timeout. **That is not a login:** Google says it cannot provide passwords or login details ✅ (Google Help). For the services themselves see §3 and the vault SOP. | N and M |

## Never
- Never put the printed codes, password or phone number in the vault, a photo, an email or WhatsApp.
- Never open the envelope for any reason except lock-out.
- Never give anyone a code over the phone or chat, even if they say they are Google.

## Addition, 7 Dec 2026 🗣 — GitHub recovery codes
GitHub's 2-step is on (Google Authenticator on the owner's phone). Its recovery codes are printed and added to the same sealed envelopes held by N and M as the Google codes (owner's decision, 7 Dec 2026; the owner will reopen and add them together). Same rules: never in the vault or on a computer; delete the downloaded file after printing; a used code means a new set and new envelopes. GitHub is the key to Supabase ✅/🗣.
