---
title: "State Court Filings Baseline Redaction"
slug: "state-court-filings-baseline"
category: "legal"
tags: ["state court", "court filings", "privacy", "PII", "baseline"]
author: "Philterd"
creator: "philterd"
version: "3.1.0"
updated: "2026-12-25"
philterCompatibility: ">=4.0.0"
useCase: "A starting policy for state-court PII redaction that covers the most common state requirements; tune it for your jurisdiction."
entities: ["SSN", "TIN", "ITIN", "ACCOUNT", "CREDIT_CARD", "BIRTHDATE", "MINOR_NAME", "DRIVERS_LICENSE", "ADDRESS", "PHONE"]
exampleInput: "Plaintiff Mary Roe (DL D1234567, SSN 123-45-6789). Witness John Q. Smith resides at 4521 Maple Avenue and can be reached at (212) 555-0187. Account 9876543210."
exampleOutput: "Plaintiff Mary Roe (DL xxxxxxxx, SSN 6789). Witness John Q. Smith resides at {{{REDACTED-address}}} and can be reached at {{{REDACTED-phone-number}}}. Account 3210."
---

## What this policy does

A **baseline** redaction policy covering the PII categories most commonly required to be redacted across U.S. state-court rules. Unlike the federal rules (FRCP 5.2, FRBP 9037), state rules vary substantially: there is no single national standard. This policy implements the *most-common* state-court requirements as the starting point; the sidecar notes call out the jurisdictional variation you'll need to research and tune for.

| Original PII | Redaction in filing |
|---|---|
| Social Security number | last 4 digits |
| Taxpayer identification number, including an ITIN | last 4 digits |
| Date of birth | year only |
| Name of a minor | initials only |
| Financial account number | last 4 digits |
| Driver's license number | fully masked |
| Witness/victim home address | fully redacted (every street address) |
| Witness/victim phone number | fully redacted (every phone number with an area code) |

This policy applies those rules as follows:

- **SSNs, TINs, and ITINs** are reduced to their last four digits (`123-45-6789` becomes `6789`). The SSN filter does not match numbers that begin with 9, so a separate `itin` pattern catches ITINs written as `9XX-XX-XXXX` or `9XX XX XXXX`. The `tin` pattern catches EINs (`XX-XXXXXXX`) and other unbroken nine-digit numbers.
- **Credit card numbers** are reduced to their last four digits with the built-in `creditCard` filter (`4111 1111 1111 1111` becomes `1111`). Only numbers that pass the card checksum are matched.
- **Financial account numbers** are reduced to their last four digits, and the label before them is kept (`Account 9876543210` becomes `Account 3210`). Account numbers are found only when `ACCT` or `ACCOUNT`, in any case, is followed by six or more digits in a row (spaces, `:` and `#` may sit between the label and the digits). Account numbers written any other way are missed and need review before filing: for example `account 8841-22107`, `Account No. 12345678`, and `Account number: 5555666677` are all left as written.
- **Driver's license numbers** are masked in full.
- **Street addresses and phone numbers** are redacted wherever they are found, whoever they belong to. The policy cannot tell a witness's or victim's address from anyone else's, so it redacts all of them rather than none.
- **Phone numbers need an area code.** The phone filter uses `leniency: VALID`, so `(212) 555-0187` is redacted but a bare local number such as `555-0187` is not. This keeps seven-digit bar numbers and docket entries from being taken for phone numbers; the cost is that a local number written without its area code stays in the filing. `leniency` needs Phileas 4.5.0 or later (Philter 4.0.0 or later).
- **Birth dates and minors' names** depend on the context sent with the request (the `c` parameter of Philter's `/api/filter`), not on the words around each date or name:
  - With the context `birth`, every date in the request is reduced to its year, including hearing dates.
  - With the context `minor`, every name the name model finds is reduced to initials, including adults' names.
  - With any other context, or none, dates and names are left as written. A date of birth or a minor's name then stays in the filing in full, as in the example output.

  A request has one context, so a filing with both a date of birth and a minor's name cannot be handled in one request. Send those passages separately with the matching context, or redact them by hand.

  Philter 4 refuses a context that does not exist, so create `birth` and `minor` once with `POST /api/contexts` (`{"name": "birth"}`) before using them. Contexts are per user, and they also hold the mappings Philter uses for referential integrity.

## When to use this

- **Civil complaints, answers, and motions** filed in state district / superior / circuit courts.
- **Family-law filings** (divorce, custody, support) where minor names and adult addresses commonly require redaction.
- **State-court probate filings** with financial-account details.
- **Civil-protection-order filings** where petitioner/witness contact information is typically protected.
- **Any state-court filing** where you want a starting baseline before tuning for the specific jurisdiction's rule.

Do **not** use this policy as a final filing-ready output without verifying against your jurisdiction's specific court rules. State rules diverge meaningfully; some require less redaction than this baseline (which is over-protective), and some require more (which means tuning is required).

## Why this is a "baseline" and not a final policy

State-court PII rules vary across at least these axes:

- **What gets redacted at all.** Some states track FRCP 5.2 closely; others add categories (driver's license, vehicle plates, biometric identifiers); a few are more permissive (only SSN and minor names).
- **What format is preserved.** Some states require last-4 of an account number; others require full redaction; a few allow first-4-and-last-4.
- **What contexts trigger redaction.** Witness and victim contact information is typically protected in domestic-violence and child-protection matters but not in routine civil cases. This policy redacts every street address and phone number; narrow that for your jurisdiction (below).
- **What records are sealed entirely.** Most states have separate rules for fully-sealed filings (juvenile delinquency, mental-health commitment, certain protective orders) that aren't a redaction problem so much as a routing problem. This policy doesn't address the routing.

## When to customize

- **Drop categories your state doesn't require.** If you're filing in a jurisdiction with a permissive rule, removing the `streetAddress`, `phoneNumber`, or `driversLicense` blocks reduces over-redaction.
- **Add categories your state requires.** Common additions: vehicle license plates, financial account routing numbers, biometric identifiers, alien registration numbers.
- **Gate addresses and phone numbers on a context.** In routine civil filings, where witness contact information is regularly disclosed, add a `condition` such as `context == "witness"` to the `streetAddress` and `phoneNumber` strategies. A value is then left as written whenever the request's context does not match, so a request sent without that context leaves every address and phone number in the filing.
- **Account number format.** The default `\b(?:ACCT|ACCOUNT)[\s:#]*(\d{6,})\b` is illustrative, and does not match forms such as `Account No. 12345678`. Replace it with the patterns your case-management system uses. Keep the number in a capture group and point `groupNumber` at it, so only the number is reduced and the label stays.
- **Local phone numbers.** If filings in your jurisdiction give phone numbers without an area code, set `leniency` to `POSSIBLE`, and expect seven-digit bar numbers and docket entries to be redacted as phone numbers.
- **Minor name detection.** If your filings have a structured field for minor parties or children, add a custom `section` filter to redact the entire section content rather than relying on context detection.

## Compliance notes

- This policy is a **starting point**, not a certified-compliant configuration for any specific jurisdiction. You must consult your court's rules of civil / criminal / family / probate procedure before relying on this policy for filed documents.
- Many state courts publish guidance on PII redaction in their **local rules** or in administrative orders separate from the rules of procedure. Check both.
- Several states have separate **electronic-filing standards** that govern PII handling for documents submitted via the court's e-filing system; those standards sometimes differ from the paper-filing rules.
- The redaction here is **technical**, not legal. Attorneys remain responsible for the accuracy and completeness of their filings, including verifying that the redaction satisfies the applicable rule.

## References

- [National Center for State Courts: Privacy and Access to Court Records](https://www.ncsc.org/topics/access-and-fairness/privacy-public-access-to-court-records/state-links)
- [FRCP 5.2: Privacy Protection For Filings Made with the Court (federal civil baseline that many states track)](https://www.law.cornell.edu/rules/frcp/rule_5.2)
- For state-specific rules, consult the court's rules of civil procedure and any local rules of the specific court of filing.

## Using this policy with Phileas

The name filter names `ph-eye-pii-en-small`, the model bundled with Philter 4.0. With Phileas, set its `modelPath` to the directory of a downloaded copy of the model, [philterd/ph-eye-pii-en-small](https://huggingface.co/philterd/ph-eye-pii-en-small).
