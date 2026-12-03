# Contributing a policy

Pull requests welcome. The process is designed to be lightweight while still keeping the library trustworthy.

## What makes a good policy

- **Specific.** Targets a well-defined use case (one compliance framework, one document type, one vertical workflow). Catch-all "redact everything" policies are less useful than focused ones.
- **Documented.** The sidecar `.md` explains what it does, when to use it, what to tune, and any compliance caveats.
- **Tested.** Comes with an `examples/inputs/<slug>.txt` and an `examples/outputs/<slug>.redacted.txt` pair so reviewers (and CI) can see the policy's effect on a representative document.
- **Licensed.** You're submitting under [Apache 2.0](LICENSE) — same as the rest of the repo.

## File layout

Community contributions go under `policies/community/<category>/`. For a community-contributed policy named `your-policy-slug` in the `healthcare` category:

```
policies/community/healthcare/your-policy-slug.json     # the policy itself
policies/community/healthcare/your-policy-slug.md       # metadata + description
examples/inputs/your-policy-slug.txt                    # representative input (optional but recommended)
examples/outputs/your-policy-slug.redacted.txt          # what the policy produces on the above input
```

Slugs are kebab-case, **globally unique across both `philterd/` and `community/`**, and match the URL the policy will get on philterd.ai (`/policies/healthcare/your-policy-slug/`). If your slug collides with an existing policy, a reviewer will ask you to rename.

**Why `community/` and not `philterd/`?** The `policies/philterd/` directory is reserved for policies maintained by the core Philterd team — we commit to keeping those current with Philter releases and regulatory changes. Community policies are owned by their contributors; both are valuable but they carry different maintenance expectations.

For a copyable policy JSON, sidecar, and synthetic example input/output pair,
start with the [community policy template](COMMUNITY_POLICY_TEMPLATE.md).
Replace its fictional examples and all metadata before submitting.

## Sidecar `.md` schema

Every policy `.json` must have a sibling `.md` with this frontmatter:

```yaml
---
title: "Human-Readable Title"            # required
slug: "your-policy-slug"                 # required, must match filename
category: "healthcare"                   # required, must match directory
tags: ["HIPAA", "Safe Harbor"]           # required, at least one
author: "Your name or org"               # required (display name)
creator: "your-name-or-org"              # required ("philterd" for core team policies; anything else for community)
version: "1.0.0"                         # required, semver
updated: "2026-05-18"                    # required, YYYY-MM-DD
philterCompatibility: ">=3.0.0"          # required, semver range
useCase: "One-sentence summary."         # required, 80-160 chars
entities: ["NAME", "DATE", "SSN"]        # required, types the policy acts on
exampleInput: "Patient John Smith..."    # optional, shown on the policy page
exampleOutput: "Patient {{NAME}}..."     # optional, shown alongside input
---

## What this policy does

Full markdown body — explains the policy, its compliance basis if any, what's tunable, citations.

## When to customize

- Concrete examples of fields that vary by deployment

## Compliance notes

If the policy targets a specific regulation, cite the relevant section and link to authoritative sources.
```

## Validating locally

Before opening a PR, run the local validator:

```bash
bash tests/validate.sh
```

This checks:
- Every `.json` parses as valid JSON
- Every `.json` has a sibling `.md`
- Every `.md` has the required frontmatter fields
- Every policy passes the JSON schema validation (schema fetched from the [phileas](https://github.com/philterd/phileas) repository)
- Golden-file tests: if `examples/inputs/<slug>.txt` exists, the policy must produce `examples/outputs/<slug>.redacted.txt` (skipped if no input file is provided)

CI runs the same checks on every PR.

CI also loads every policy into `philterd/philter:4.0.0` and redacts a sample with it, and fails if Philter refuses a policy or cannot redact with it. To run the same check against your own Philter:

```bash
PHILTER_API_KEY=sk_... bash tests/load-in-philter.sh
```

Set `PHILTER_URL` if Philter is not at `https://localhost:8080`.

## Naming conventions

- **Slugs**: kebab-case, descriptive. `hipaa-safe-harbor` not `hsh` or `hipaa_safe_harbor`.
- **Categories**: existing directories preferred. Open an issue first if you think a new category is warranted.
- **Tags**: title-case, specific. Prefer existing tags over inventing new ones; check existing policies first.

## Versioning your policy

Each policy carries its own semver in the `.md` frontmatter:

- **Major** — breaking change (a previously-redacted entity is now passed through, or vice versa)
- **Minor** — additive change (new entity type added, new condition supported)
- **Patch** — bugfix or wording (typo in a regex, clarified description)

Bump the version and update the `updated:` date on every change.

## Compliance disclaimer

Policies in this repo are starting points, not legal advice or compliance certification. If you're submitting a policy that targets a specific regulatory framework (HIPAA, GDPR, PCI DSS, etc.), include citations and be explicit in the markdown about what the policy does and doesn't cover. Reviewers may ask for tightening of compliance claims.

## Licensing and sign-off

This project is licensed under [Apache 2.0](LICENSE), and contributions are accepted under the same license. Sign off every commit with `git commit -s` to certify the [Developer Certificate of Origin](https://developercertificate.org/); a required check enforces it. See the [Philterd contributing guide](https://github.com/philterd/.github/blob/main/CONTRIBUTING.md#licensing-and-sign-off) for how to sign off commits you have already made.

Before your pull request can be merged, you also need to sign the [Philterd Individual Contributor License Agreement](https://github.com/philterd/.github/blob/cla-v1/CLA.md). A bot comments on your first pull request with how to sign; one signature covers every Philterd repository.
