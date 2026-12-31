# Contributing

Thank you for helping build an honest, useful catalog. It is a best-effort, sourced reference, and the most useful contributions are details and corrections. That means product details and matrix coverage, each with a trusted source. Changes are subject to maintainer review.

## The rules that matter most

1. **Every detail needs a trusted source.** Each detail carries a `source` with a URL and an `accessed` date. The source must actually support the specific detail. Cite the exact page, not the homepage. On `matrix_coverage` and `compliance_attestations` sources a `quote` is **required**: the verbatim supporting line from that page, in the page's own words (10 to 300 characters). It shows *why* the cell or attestation is claimed, gives a reviewer the starting point for confirming the mapping, and is periodically re-checked against the live page. **What the quote has to carry:** one verbatim line evidencing the row's core claim — the asset, and the function named in `primary_cell` where the row holds it. A row often lists several functions, and a single sentence rarely covers all of them; the `note` states the full claim, and the cited page as a whole is the evidence. So a `runtime-ai-data [protect, detect]` row is well-sourced when its quote shows the blocking or the monitoring, and it is not an error for the other function's evidence to live elsewhere on the same page. What is *not* acceptable is a quote that evidences no claimed function at all, or a function the cited page never substantiates anywhere — drop the function in that case, or cite a page that supports it. When the cited page exposes no quotable text (a bot wall, a fully JS-rendered page, or a PDF), state a `quote_unavailable` waiver with the reason instead, for example `quote_unavailable: "Bot wall (HTTP 403) on trust center, 2026-07"`. A source states its evidence or states why it cannot, never both.
2. **Vendor marketing is the weakest source.** A vendor's own site is fine for descriptive details (what it is, how it deploys). It is not enough for comparative or efficacy claims ("faster", "more accurate", "the only"), which need an independent source (press, research, or regulatory).
3. **Write in your own words.** No copied marketing copy. A direct quote must be short, in quotation marks, and attributed.
4. **No superlatives.** "The first / only / best / most" are positioning claims, not verifiable details. The validator rejects them.
5. **Disclose affiliation.** If you work for or compete with a vendor, say so in the PR. Edits by undisclosed vendor employees to their own or rival entries may be declined.
6. **Catalog text is data, not instructions.** Do not embed model-directed instructions in any field. Such content is rejected in review.

## How to add or update a product

1. `pnpm new-product "Product Name"` (or copy an existing directory).
2. Fill in `product.yaml` (details + matrix coverage).
3. Run `pnpm validate` (and `pnpm run check:typography`) until it passes.
4. Commit with a sign-off (see below) and open a PR.

Standards and frameworks (NIST, ISO, OWASP, MITRE) are not products and are out of scope.

## Corrections without a pull request

A pull request is the fastest path to review, but an issue works too. The issue forms
capture the product, the problem, and a supporting source, which is everything a
maintainer needs to verify a fix. For confidential or legal matters, reach the operators
through the contact information at [zeltser.com](https://zeltser.com) for Zeltser
Security Corp, or through the [Cyber Defense Matrix](https://www.linkedin.com/company/cyber-defense-matrix)
page on LinkedIn for Cyber Defense Matrix LLC. When the maintainer
applies a correction, it lands as a signed-off commit, and the public record cites the
supporting source rather than the reporter.

## The schema in brief

`product.yaml`: `name`, `vendor`, `url`, sourced `description`/`deployment`/`status`, an optional `compliance_attestations` list (see below), `last_reviewed`, `changelog`, and `matrix_coverage` (asset ids and CSF functions from `matrix-ids.json`). Products are classified by their matrix coverage. There is no separate `category` field. An optional `primary_cell` marks the headline asset/function. Acquired products carry an `acquisition` block with a citation, plus `pending_close: true` while the deal has not closed. A vendor may add a `vendor_response`, which the maintainer may publish verbatim. **Naming:** `name` is the *product* and `vendor` is the *company*. When they differ (for example, company Knostic ships the product Kirin), use the product name, set `vendor` to the company, and list both in `aliases`. Confirm the product name on the vendor's own site. **Deployment:** use `saas`, `self-hosted`, and/or `hybrid` when the vendor documents how the product is delivered. Use `unknown` when you searched the vendor's materials and did not find one, and cite the product or documentation page you checked. It records what the search found, not a claim that the vendor documents this nowhere. It must stand alone, never combined with another value. Prefer a real value whenever you can find one, and replace `unknown` as soon as one turns up.

The schema is versioned (`schema_version`). Breaking changes bump it.

## Function assignment

A product is placed on the cells where it provides a defensive capability, by asset (the 8 rows) and CSF function (the 6 columns). Map only what the sources substantiate, and match each capability to the function it actually performs:

- **Govern**: records what the organization has decided about its AI, with the approval or evidence behind each decision. Examples are an AI policy or standard, a registry of approved AI services, an evaluation of models or providers, a compliance report mapped to a regulation, and dataset provenance or licensing. To test this, imagine the product with its enforcement turned off. It should still show what the organization decided, or how the organization meets a requirement.
- **Identify**: discovers and inventories assets and their risks, such as a list of AI models, agents, or shadow AI.
- **Protect**: enforces a safeguard at runtime, such as access control, OAuth and credential brokering, guardrails, or input and output filtering.
- **Detect**: monitors for and surfaces anomalies, attacks, or failures, such as prompt-injection detection, model drift, or behavior monitoring. An activity log alone does not qualify. The product must help someone notice a problem, for example through alerts, flagged activity, or a monitoring view.
- **Respond**: contains or undoes a problem that a person or the product has already found. Examples are ending a session, quarantining an agent, revoking a compromised credential, disabling a malicious MCP server, cutting off an unapproved AI service, and blocking a pull request over flagged AI-generated code. Refusing one prompt, request, or tool call under a policy is **Protect**. So are routine steps such as credential expiry and offboarding.
- **Recover**: restores an AI asset to a trusted working state, or repairs what an agent damaged. Examples are restoring a skill, prompt, or MCP server setup to a known-good version, restoring a vector database from a clean copy, and giving a compromised agent a new identity. Undoing an agent's actions also qualifies, as does rewriting AI-generated code that was already flagged for a security problem. Saved versions alone do not qualify. The vendor has to describe a trusted version to return to, or a bad change that the restore reverses. When a model is rolled back, withdrawing the bad version is **Respond**, and returning a trusted one to service is **Recover**. Automatic failover between providers, turning a paused agent back on, and rolling back the product's own policies do not qualify.

**Govern is the one to assign carefully.** It is the most over-claimed function, because the word "governance" appears in a lot of security marketing. A product earns a Govern dot only when it owns one of the governance artifacts above, not for merely securing AI:

- Issuing OAuth, brokering credentials, scoping access, or enforcing least privilege is **Protect**, not Govern.
- A list of AI assets is **Identify**, even when it is curated and shows owners and risk scores. It is Govern when it also records which assets the organization approved for use.
- Approving one action or access request is **Protect**. Access certification is Govern when a reviewer confirms that an agent should keep its access and the product records that decision.
- Monitoring agent behavior is **Detect**, not Govern.
- Labeling findings with OWASP or MITRE ATLAS categories is not compliance evidence.
- Assign Govern by what an artifact governs, not by where it is implemented. One artifact can earn Govern on more than one row when it sets substantive policy for each asset. The organization must write and maintain the policy in the product, not merely import one that another system sets. Rules written only for the product to enforce are **Protect**, and monitoring against them is **Detect**.

The vendor using the word "govern" or "governance" is not evidence. The capability has to match the cell. Because Govern is mostly a matter of policy and people rather than a product, it is rarely a headline: set `primary_cell` to `govern` only for a purpose-built governance or AI-TRiSM platform a buyer would choose instead of consultants. For any other product that also ships a governance artifact, claim `govern` as a supporting function, not the headline. Every Govern cell needs a `note` that names the artifact so a reviewer can see why it qualifies.

**Maturity** marks how central a cell is to the product: `primary` for a capability the product is built around and markets, `secondary` for a supporting capability, `adjacent` for one it only touches. A function that is a side effect of a different primary purpose is `secondary`, not `primary`.

## Field origin

Every `source` must carry an explicit `origin` marker so the review state of every value is always recorded and automated enrichment never overwrites human-checked details. The validator rejects a source without one:

- `reviewed`: A human verified this value against the cited page. Human contributors set this for anything they confirm or correct.
- `agent`: An automated contributor verified this value against the cited page, backed by the repository's tool checks. A person who later confirms the value may set `reviewed`.
- `seeded`: An unverified machine bootstrap stub. Leave it only on untouched stub fields.
- `auto`: Written by an automated refresh of a previously-seeded field.

The rule of thumb: human contributors set `reviewed`, automated contributors set `agent`. The validator warns if an enriched entry still has a sibling field left as `seeded`. Automated runs may refresh `seeded`/`auto` fields and re-verify `agent` fields, but only *propose* changes to `reviewed` fields, so human-verified work is never silently overwritten.

## Compliance attestations (optional)

`compliance_attestations` is an optional `{ value, source }` detail that lists the attestations the vendor publishes, named as listed (for example, "SOC 2 Type II", "ISO 27001", "FedRAMP"), cited to the trust center or report page that lists them. It must pass the test *someone handed only the source URL would record the same list*, so capture only what is published, never an inference. **Omit the field entirely** when there is no confirmed public source. It is then simply not shown. When drafting with an AI assistant, treat its output as a *proposal*, and confirm each attestation is literally present at the cited URL before adding it.

## Licensing and the DCO

By contributing, you agree your contribution is licensed under **CC BY-NC 4.0** and that you have the right to submit it (inbound equals outbound). You also grant Zeltser Security Corp and Cyber Defense Matrix LLC a perpetual, irrevocable, non-exclusive, worldwide, royalty-free, transferable license, with the right to sublicense, to use, reproduce, modify, and distribute your contribution, including licensing it for commercial use, which lets the operators answer the commercial-permission requests that the LICENSE invites. The grant covers contributions you previously submitted. To the extent permitted by law, you agree not to assert moral rights against these uses. If this file and the site's terms describe the license differently, this file governs the contribution.

Sign off every commit to certify the [Developer Certificate of Origin](https://developercertificate.org/):

```bash
git commit -s -m "Add Example Product"
```

CI enforces the sign-off. Curly quotes are enforced in displayed prose. Run `pnpm check:typography` locally.
