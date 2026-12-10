## Summary

<!-- Intent, non-goals, and the registry/generator/config changes made. For registry-meaning changes, state what the projection and any cross-origin consumer will see. -->

## Related issue or advisory

<!-- Use `Closes #N` only when this pull request fully satisfies the issue's acceptance criteria, including evidence and durable artifact updates. Otherwise use `Related to #N`. Reference published advisories rather than reproducing confidential detail. -->

## Public commitments

<!-- Does this change affect a public commitment (privacy policy, published guarantees or limits, security controls)? Write "none", or say which one and who decided. -->

- 

## Change classification

- [ ] Implementation-only — no externally visible behavior change
- [ ] Behavioral — the rendered directory or registry output changes
- [ ] Public-claim — public claims or their limitations change
- [ ] Security-sensitive — `customHttp.yml` headers, CORS, or trust boundaries
- [ ] Data-semantics — registry meaning, identifiers, tiers, or Passport eligibility

## Verification evidence

<!-- Bind evidence to a commit SHA or deployment. "All checks passed" is not evidence unless linked and reproducible. -->

- Generator idempotency: `node build/generate.mjs && git diff --exit-code`
- Registry schema validity (if changed):
- Deployed headers / live-site check (if relevant):
- Independent review:

## Completion checklist

- [ ] Registry change and regenerated output committed together
- [ ] Evidence bound to a revision or deployment
- [ ] Public disclosure reviewed — no secrets, personal data, or actionable vulnerability detail
