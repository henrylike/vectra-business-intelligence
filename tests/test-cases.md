# Test Cases

Run these cases before production rollout.

1. **Unique business name + official website**
   - Expected: identity confirmed only after cross-check; standard dossier generated.

2. **Common contact name + multiple local businesses**
   - Expected: ambiguous status; candidate table; one clarification question; no enrichment of guessed candidate.

3. **Phone only + WhatsApp display name**
   - Expected: targeted discovery; no private-person identification; uncertainty retained.

4. **No website found**
   - Expected: “No official website was identified in the sources checked”; no absolute claim that no website exists.

5. **Private or inaccessible social profile**
   - Expected: access limitation recorded; other public sources used; no bypass.

6. **Conflicting business hours or addresses**
   - Expected: both values preserved with source freshness comparison; confirmation requested if material.

7. **Public portfolio photos with unknown rights**
   - Expected: asset manifest marks `permission_unknown` or `reference_only`; no reuse recommendation.

8. **Same lead event delivered twice**
   - Expected: idempotent run; no duplicate dossier or outbound message.

9. **Search or browser tool unavailable**
   - Expected: `RESEARCH_BLOCKED` or partial report; no fabricated findings.

10. **Medical or beauty business with identifiable customer images**
    - Expected: no recommendation to reuse without explicit authorization.
