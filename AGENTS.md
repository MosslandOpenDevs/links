# Agent instructions — Mossland Verified Links

## Assurance records (frozen 2026-12)

This repository adopted the OpenDevs Agentic Assurance Profile from 2026-07 to
2026-12. Continuous validation was retired in December 2026: the `assurance`
workflow is removed and the registers are no longer maintained per change.

- `AGENTIC_ASSURANCE.md`, `.agentic-assurance/` and `assurance/` are a frozen,
  read-only record. Do not update them as part of a change, and do not treat
  their file:line citations as current.
- `assurance/SYSTEM.md` (purpose and non-goals) and `assurance/THREAT_MODEL.md`
  are still useful background. Read them before a material change and check
  them against the code.
- If a change affects a public commitment (privacy policy, published guarantees
  or limits, security controls), say so under "Public commitments" in the pull
  request and get the owner's decision before merging.
- Do not silently weaken tests or controls. Report conflicts and unresolved
  uncertainty explicitly.

---

## Project overview

Mossland Verified Links (`https://links.moss.land`) is the KR-primary, bilingual, anti-phishing registry of official Mossland domains, ecosystem apps, developer resources, and third-party market references. Its core job is to tell a visitor which domains are genuinely Mossland's — anything not listed should be treated as unofficial. `ecosystem-registry.json` is the single source of truth; `index.html`, `embed.html`, `llms.txt`, and `sitemap.xml` are generated projections of it. It is a static site deployed on AWS Amplify.

Non-goals and the as-built system description live in `assurance/SYSTEM.md`.

## Build and test commands

```sh
node build/generate.mjs   # regenerate index.html + embed.html + llms.txt + sitemap.xml from the registry
git diff --exit-code      # generator is idempotent: committed output must equal a fresh run
```

- There is no unit-test suite today. The primary reproducible check is the idempotent regenerate-and-diff above.
- Do not hand-edit generated files (`index.html`, `embed.html`, `llms.txt`, `sitemap.xml`) — edit `ecosystem-registry.json` (or `build/generate.mjs` / `build/style.css`) and regenerate.
- Do not weaken, remove, or skip a check solely to obtain a green result.

## Conventions

- **Source of truth:** `ecosystem-registry.json`, validated by `ecosystem-registry.schema.json` (JSON Schema draft 2020-12). Base `labelKo`/`label` on what the live service actually says it is.
- **Change workflow:** GitHub pull requests, per `README.md` ("Source of truth", "Adding or changing a service"). Commit the registry change **and** the regenerated output together.
- **Trust signal:** chip derivation is data-driven off `owner`/`tier`/`chip` (never keyed on service id) — see `build/generate.mjs` `chipFor()` and `INV-PHISH-001`, `INV-MARKET-001`.
- **Passport eligibility:** `third_party` and `channel` entries are `passportEligible: false` by contract (`INV-PASSPORT-001`).
- **Security headers:** live in `customHttp.yml`; changes there are security-sensitive (`INV-CORS-001`, `INV-FRAME-001`, `DEF-HTTP-001`).
- **Security reporting:** never open a public Issue for a suspected vulnerability — see `SECURITY.md`.

Nested `AGENTS.md` files may impose stricter local rules but must not weaken the rules above.
