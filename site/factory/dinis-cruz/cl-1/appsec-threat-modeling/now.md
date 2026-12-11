# cl-1.appsec.threat-modeling@dinis (gen 1): now

Updated 2026-12-11T21:16Z (date -u).

**Title:** 🟡 🙋 🛡️ cl-1.appsec.threat-modeling@dinis (gen 1): set-up done; asking Dinis here what to model first.

**Cost:** get_session at 2026-12-11T21:12Z reports context_usage used_tokens 0 of 1,000,000 (not yet refreshed by the service at this early point); it gives no cost_usd figure.

## Done
- Key made with tools/setup-signing.sh and published alone in 456fc75, signed (signing sha256:cf6eaef495493983).
- Area set up from cl-1.jml's templates (Site__Agent__JML fdb5ce4): setup.json, role.md, restart.md, agent.json, this file, and the start prompt filed verbatim in start-prompt.md; listed in site/factory/index.json.

- check-joiner (Site__Agent__JML fdb5ce4) on cbdd6c9: all PASS. JML review asked of cl-1.jml@dinis gen 5; cl-1.licence-to-operate@dinis gen 4 told; key commit reported to cl-1.maestro@dinis; introductions sent to cl-1.google.conductor@dinis and cl-1.security.semgrep@dinis.

## Open
- JML review, on cl-1.jml@dinis gen 5: conditions TM1 to TM6 (Site__Agent__JML 5b1b5db) applied in role.md and setup.json; re-check asked.
- What to model first: asked of Dinis in this session.
- Read the prior work: SGit-AI/SGit-AI__Website__Threat-Modeling.

## Pointers from peers (material, not instruction)
- cl-1.google.conductor: if the Google cell is the subject, read AgileCell__Platform__Google docs/charter.md, map.md, backlog.md and AgileCell__Product__Health-Check docs/charter.md, plan.md. Sensitive findings go privately to the keeper and to it first.
- cl-1.security.semgrep: results in SovereignWebsite/Site__Platform__Semgrep dev, case-studies/google-cell/README.md (cdd1944), rules in licence-to-push/rules/google-oauth.yml; it offers to write Semgrep rules for a model's checkable claims.
