---
title: "FRCP 5.2 Federal Civil Filing Redaction"
slug: "rule-5-2-federal-civil"
category: "legal"
tags: ["FRCP 5.2", "federal civil", "court filings", "privacy", "PII"]
author: "Philterd"
creator: "philterd"
version: "3.1.0"
updated: "2026-12-25"
philterCompatibility: ">=4.0.0"
useCase: "Redact federal civil filings per FRCP 5.2: last 4 of SSN/TIN/ITIN/account/card, and birth dates to year or minors' names to initials when a context is set."
entities: ["SSN", "TIN", "ITIN", "ACCOUNT", "CREDIT_CARD", "BIRTHDATE", "MINOR_NAME"]
exampleInput: "Plaintiff Jane Doe (SSN 123-45-6789) and defendant Robert Roe (ITIN 912-78-4321) for account 1234567890."
exampleOutput: "Plaintiff Jane Doe (SSN 6789) and defendant Robert Roe (ITIN 4321) for account 7890."
---

## What this policy does

Implements the privacy-protection requirements of [Federal Rule of Civil Procedure 5.2](https://www.law.cornell.edu/rules/frcp/rule_5.2), which governs documents filed in U.S. district courts in civil matters. The rule requires that filings include only:

| Original PII | Permitted in filing |
|---|---|
| Social Security number | last 4 digits |
| Taxpayer identification number | last 4 digits |
| Date of birth | year only |
| Name of a minor | initials only |
| Financial account number | last 4 digits |

This policy is the federal-civil sibling of [`rule-9037-bankruptcy`](../rule-9037-bankruptcy/) (which covers FRBP 9037 for bankruptcy filings). The redaction rules are identical between the two; the difference is which courts they apply in. Use this policy for federal district court civil matters; use the 9037 policy for bankruptcy.

This policy applies those rules as follows:

- **SSNs, TINs, and ITINs** are reduced to their last four digits (`123-45-6789` becomes `6789`). The SSN filter does not match numbers that begin with 9, so a separate `itin` pattern catches ITINs written as `9XX-XX-XXXX` or `9XX XX XXXX`. The `tin` pattern catches EINs (`XX-XXXXXXX`) and other unbroken nine-digit numbers.
- **Credit card numbers** are reduced to their last four digits with the built-in `creditCard` filter (`4111 1111 1111 1111` becomes `1111`). Only numbers that pass the card checksum are matched.
- **Financial account numbers** are reduced to their last four digits, and the label before them is kept (`ACCT 1234567890` becomes `ACCT 7890`). Account numbers are found only when `ACCT` or `ACCOUNT`, in any case, is followed by six or more digits in a row (spaces, `:` and `#` may sit between the label and the digits). Account numbers written any other way are missed and need review before filing: for example `account 8841-22107`, `Account No. 12345678`, and `Account number: 5555666677` are all left as written.
- **Birth dates and minors' names** depend on the context sent with the request (the `c` parameter of Philter's `/api/filter`), not on the words around each date or name:
  - With the context `birth`, every date in the request is reduced to its year, including hearing and transaction dates.
  - With the context `minor`, every name the name model finds is reduced to initials, including adults' names.
  - With any other context, or none, dates and names are left as written. A date of birth or a minor's name then stays in the filing in full, as in the example output.

  A request has one context, so a filing with both a date of birth and a minor's name cannot be handled in one request. Send those passages separately with the matching context, or redact them by hand.

  Philter 4 refuses a context that does not exist, so create `birth` and `minor` once with `POST /api/contexts` (`{"name": "birth"}`) before using them. Contexts are per user, and they also hold the mappings Philter uses for referential integrity.

## When to use this

- **Civil complaints and answers**
- **Motions and supporting declarations** filed with personal information from parties, witnesses, or third parties
- **Discovery responses being filed with the court** (note: most discovery is *served* between parties and not filed; only filed discovery is in scope)
- **Trial and pretrial submissions** that include the protected categories
- **Any document filed in a U.S. district court civil case** that originated outside the court system

Specialized federal proceedings have their own rules that supersede FRCP 5.2:

- **Bankruptcy:** use [`rule-9037-bankruptcy`](../rule-9037-bankruptcy/) instead.
- **Criminal:** Federal Rule of Criminal Procedure 49.1 (similar but not identical scope).
- **Immigration / administrative:** court-specific rules.

## When to customize

- **Account number format.** The default `\b(?:ACCT|ACCOUNT)[\s:#]*(\d{6,})\b` is illustrative. Replace it with the patterns your case management system uses. Keep the number in a capture group and point `groupNumber` at it, so only the number is reduced and the label stays.
- **TIN format.** The `tin` pattern matches the `XX-XXXXXXX` EIN format and unbroken nine-digit numbers. ITINs (`9XX-XX-XXXX`) are not matched by the SSN filter, which skips numbers that begin with 9, so the `itin` pattern catches them.
- **Minor detection.** If your filings have a structured field for minor names, add a custom `section` filter to redact the entire section content.
- **Per-rule overrides.** FRCP 5.2(d) allows filing unredacted documents under seal with court permission. This policy assumes you want full redaction. If you're preparing a filing for the protected order, use a less aggressive variant or pass through unmodified.
- **Court-specific local rules.** Many district courts have local rules that supplement FRCP 5.2 (e.g., redacting witness home addresses, redacting alien-registration numbers in immigration-related matters). Layer those on top of this baseline.

## Compliance notes

- **Federal Rule of Civil Procedure 5.2** has been in effect since December 1, 2007. It applies to all documents filed with the U.S. district courts in civil matters.
- This policy implements only the **privacy-protection redactions** required by FRCP 5.2(a). It does **not** handle the additional sealing or restricted-access provisions of FRCP 5.2(d) (motion to file under seal) or 5.2(e) (additional protections by court order).
- FRCP 5.2(b) provides several **exemptions**: the redaction requirements do not apply to financial-account numbers identifying the property allegedly subject to forfeiture, the record of an administrative or agency proceeding, the official record of a state-court proceeding, the record of a court or tribunal if not subject to the privacy-protection rule, or filings covered by 5.2(c) (Social Security or immigration-related cases). Configure exemption handling in your filing workflow; this policy does not automatically detect those contexts.
- Attorneys remain responsible for the accuracy of their filings. This policy is a tool to reduce manual redaction work, not a substitute for attorney review.

## References

- [FRCP 5.2: Privacy Protection For Filings Made with the Court](https://www.law.cornell.edu/rules/frcp/rule_5.2)
- [FRBP 9037: Privacy Protection For Filings Made with the Court (bankruptcy)](https://www.law.cornell.edu/rules/frbp/rule_9037)
- [Federal Rule of Criminal Procedure 49.1: Privacy Protection For Filings Made with the Court](https://www.law.cornell.edu/rules/frcrmp/rule_49.1)
- [Judiciary Privacy Policy and Public Access to Electronic Case Files](https://www.uscourts.gov/rules-policies/judiciary-policies/privacy-policy-electronic-case-files)

## Using this policy with Phileas

The name filter names `ph-eye-pii-en-small`, the model bundled with Philter 4.0. With Phileas, set its `modelPath` to the directory of a downloaded copy of the model, [philterd/ph-eye-pii-en-small](https://huggingface.co/philterd/ph-eye-pii-en-small).
