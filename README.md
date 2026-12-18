# know-your-exposure
# Know Your Exposure

A free, open, plain-language security guide, self-audit checklist and "Where am I exposed?" self-check for journalists and other non-technical people in India. It translates existing security research and official guidance into actions anyone can follow on their own phone.

> **Status:** planning. The evidence matrix and checklist content are drafted; the web page is not built yet.

## What this project is

| Part | What it does | Status |
|---|---|---|
| Guide | About 12 pages, organised by attack path, explaining how each attack works and which control stops it | Planned |
| Security self-audit | About ten yes/no questions that return a prioritised action list | Drafted in `CHECKLIST.md` |
| "Where am I exposed?" self-check | Builds free search links for *your own* details and shows removal steps | Drafted in `CHECKLIST.md` |
| India rights and reporting page | One page, information only, date-stamped, linked to official texts | Planned |
| Evidence matrix | Every claim traced to a primary source | Started in `EVIDENCE_MATRIX.md` |

## Principles (these are rules, not goals)

1. **No data collection.** Everything runs in your browser. No accounts, no server, no analytics on answers, nothing stored or sent.
2. **Free only.** No paid services, no API keys, no scraping. Search links open in your own browser and you run the searches yourself.
3. **Self-lookup only.** The self-check is built for checking *yourself*. It never fetches, stores or combines results, and it is not a tool for looking up other people.
4. **Defensive and non-political.** Sources are technical and defensive. No commentary on politics, parties or government policy, and no attribution of attacks.
5. **Honest limits.** The tools never say you are "safe". They give prioritised actions and say what each action cannot do. If you suspect your device is compromised, they point you to specialist help.
6. **Information, not legal advice.** Every legal statement is date-stamped and linked to its official source.

## Repository layout (planned)

```
README.md            this file
CHECKLIST.md         checklist content: questions, actions, why it works, sources
EVIDENCE_MATRIX.md   claim, source, date, what it means for a user
docs/                guide text (English, Hindi, second Indian language)
site/                static web page (HTML, CSS, JavaScript only, no third-party scripts)
```



## Contributing

Corrections to facts are the most useful contribution: open an issue with the source. Translations are welcome once the English text is stable. Please do not add trackers, analytics on user answers, scraping or anything that sends user input anywhere.

## Disclaimer

This project provides general information only. It is not legal advice and it cannot detect or confirm that a device is compromised.
