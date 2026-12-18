# Checklist content (draft v0)

Each item follows the same pattern: **Question → If "No", do this → Why it works → Source.**
Sources are listed in `EVIDENCE_MATRIX.md`. Items marked *verify* must be checked against the primary source before publishing.

## Part A: Security self-audit (about 10 questions)

| # | Question | If "No", do this | Why it works | Source |
|---|---|---|---|---|
| 1 | Are your phone's operating system and main apps (WhatsApp, browser, banking) up to date? | Turn on automatic updates; update now from the official app store only | Attacks often use flaws that already have a fix. Updating removes the flaw | CERT-In advisory CIVN-2026-0576 (26 Nov 2026); CPJ kit |
| 2 | Is your email password long, unique and not reused anywhere? | Make it a long passphrase; use a password manager | Reused passwords let one breach unlock many accounts. Email can reset everything else | CPJ kit |
| 3 | Is two-factor authentication on for email, social media and banking? | Turn it on; prefer an authenticator app or security key over SMS | A stolen password alone is no longer enough | CPJ kit |
| 4 | Do you have your backup codes stored safely? | Print or store them in your password manager | If you lose your phone you can still get back in | CPJ kit |
| 5 | When an unexpected message asks you to click or open something, do you check it another way first? | Verify by calling the sender; do not tap urgent links; preview attachments | Phishing works by speed and trust, so a second channel breaks it | CPJ kit; CERT-In advisory |
| 6 | Is your phone locked with a long PIN or passphrase, and is device encryption on? | Set a longer PIN; check encryption in settings (*verify steps per phone*) | Encryption protects data if the phone is lost, but only with a strong lock | CPJ kit |
| 7 | Do your messaging apps have a PIN or registration lock, and disappearing messages if you need them? | Turn these on in the app settings | They limit what someone can read if they get your phone or your number | CPJ kit |
| 8 | Have you checked "logged-in devices" on your main accounts, including WhatsApp Web, and logged out any you don't recognise? | Review account activity; log out unknown devices; never leave sessions open on shared computers | An attacker who is already logged in does not need your password | CPJ kit; I4C advisory (*verify primary source*) |
| 9 | Do you have a recent backup of important data? | Back up to an encrypted drive; know how to restore | A backup turns a lost or locked phone into an inconvenience | CPJ kit |
| 10 | Have you looked yourself up online lately? | Do Part B | You can only remove what you know is public | CPJ kit |

**Optional, for people at high risk only:** on Apple devices, Lockdown Mode is an extreme, optional protection. Apple says it is designed for the very few people who might be personally targeted by sophisticated attacks, that most people are never targeted, and that it limits some features. Do not recommend it to everyone.

**What this checklist cannot do:** it cannot tell you whether your device is infected. If you suspect compromise, contact a specialist helpline (for example Access Now's Digital Security Helpline) and, if there is fraud or impersonation, report it (see Part C).

## Part B: "Where am I exposed?" self-check

The page builds search links from details you type. **You run every search yourself in your own browser.** The page never fetches results and stores nothing. Use a private window and your own details only.

| Check | How the link or query is built | What to look for | Source |
|---|---|---|---|
| Name searches | `"Full Name"`, `"Full Name" "city"`, `"Full Name" "phone"` | Your address, phone, date of birth, workplace | CPJ kit |
| Phone and email | `"phone number"` in the formats people use (with and without +91); `"email address"` | Where they appear in public pages and documents | CPJ kit |
| Documents | `"Full Name" filetype:pdf` | Old resumes, forms or lists that show contact details | Standard search operators (*verify wording*) |
| Specific sites | `site:example.com "Full Name"` for sites you use | What each site shows publicly | Standard search operators |
| Your photo | Reverse image search with a photo of yourself | Where else it appears | CPJ kit (*tool choice to verify, e.g. Google Lens, TinEye*) |
| Breaches | Link out to haveibeenpwned.com; user types their own email on that site | Accounts that appeared in known breaches | CPJ kit |
| Old web copies | Look up your own pages on the Wayback Machine | Old copies that still show your details | CPJ kit |
| Maps | Look at your home on online maps | Whether your house is visible | CPJ kit |
| Monitoring | Set up Google Alerts for your name and common misspellings | New public mentions | CPJ kit |
| Social media | Review privacy settings; ask family to review theirs | What strangers can see | CPJ kit |
| Google "Results about you" | Link to Google's own tool | Results showing your contact details | *Not in the CPJ kit. Verify it is available in India* |

## Part C: Removal and reporting playbook

| If you find... | Do this | Notes |
|---|---|---|
| Your details on a social media profile | Change privacy settings or remove the post; ask the other person to remove it | Start here: it is free and fast |
| Your details in search results | Use the search engine's own removal or "Results about you" tool (*verify in India*) | Removing a search result does not remove the page itself |
| Old copies on the Wayback Machine | Follow the Internet Archive's removal instructions | CPJ kit mentions this step |
| Your email in a breach | Change that password, turn on two-factor authentication, delete the account if unused | CPJ kit. Once DPDP Rule 8 applies (mid-May 2027) a company may keep some data and logs for at least one year even after you delete the account |
| Your house visible on maps | Ask the map service to blur it | CPJ kit |
| A page on another website | Contact the site owner or use its report or removal form | No automatic right yet, see below |
| Someone impersonating you, or fraud | Report on cybercrime.gov.in; for financial fraud call 1930 straight away; keep screenshots | Identity theft (IT Act s.66C) and cheating by personation (s.66D) each carry up to 3 years and a fine up to Rs 1 lakh |

**Data protection rights (information only):** India's Digital Personal Data Protection Rules, 2025 were notified in November 2025. The rights to access, correct and erase personal data become enforceable from mid-May 2027 (sources give 13 or 14 May; confirm in the official gazette). Until then, rely on platform tools and removal requests. Once the rules apply, companies must also publish how to exercise your rights and answer grievances within 90 days (Rule 14), and tell you about breaches (Rule 7). This is not legal advice.

## Do-Not list for this file

- Do not add any check that sends user input to a server or to a service with an API key.
- Do not add a check that scrapes, automates searches or combines results.
- Do not add political cases, parties or named individuals.
- Do not add tools or sites you have not tested for free use.
