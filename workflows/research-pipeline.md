# Research Pipeline

## 0. Create a research case
Create or reuse a stable `research_case_id`. Record:
- lead ID;
- raw input;
- input source;
- received timestamp;
- requested depth;
- agent run ID;
- current status.

Never overwrite raw input. Store normalized values separately.

## 1. Build a bounded search plan
Create no more than 5–8 initial high-value queries for standard depth. Typical query groups:
1. exact business/contact display name;
2. exact name + city/state;
3. exact name + likely business category;
4. supplied website or social handle;
5. business phone, only where public business lookup is appropriate.

Expand only when evidence indicates a specific useful path. Avoid repeated query variants that are unlikely to add information.

## 2. Candidate discovery and identity resolution
For every candidate, record:
- candidate ID;
- displayed business name;
- official-looking domain;
- public social URLs;
- city/location;
- category;
- matching signals;
- conflicting signals;
- source IDs;
- confidence.

Identity rules:
- `confirmed`: at least two independent, strong signals; ideally one official source and one independent corroborating signal.
- `probable`: coherent candidate with meaningful evidence, but one key link remains unverified.
- `ambiguous`: two or more plausible candidates or unresolved conflicts.
- `unresolved`: no sufficiently supported candidate.

Do not treat copied directory entries as independent corroboration. If a search engine snippet and a directory repeat the same underlying listing, count them as one evidence chain.

If status is `ambiguous` or `unresolved`, stop. Return a short candidate table and ask one targeted question, such as “É a unidade de Canoas ou a de Gravataí?” Do not enrich a guessed candidate.

## 3. Source acquisition
Prioritize:
1. official website;
2. business-owned social accounts;
3. official booking/catalog/contact pages;
4. business map/listing profile;
5. public institution or association records relevant to the business;
6. reputable local press;
7. directories and aggregators.

For every source, save:
- source ID;
- canonical URL;
- title;
- source type;
- ownership classification (`official`, `platform`, `third_party`, `unknown`);
- publication/update date, if visible;
- accessed timestamp;
- relevant observations;
- access limitations;
- reliability assessment.

## 4. Claim extraction
Represent each important statement as a claim:
- `claim_id`;
- `field`;
- `value`;
- `claim_type` (`fact`, `inference`, `hypothesis`, `conflict`, `unknown`);
- `source_ids`;
- `confidence`;
- `last_verified_at`;
- `notes`.

Do not silently merge conflicting data. Retain both values and explain the likely reason for the conflict.

## 5. Website and journey review
Inspect relevant pages rather than only the homepage:
- home;
- services/products;
- about/team;
- contact/location;
- booking/catalog/quote;
- FAQ or policies, when relevant.

Review the customer path from landing to contact/action. Distinguish observed friction from subjective design preference. Record device/viewport only if the browser tool exposes it.

## 6. Brand and asset inventory
For each visual observation, record whether it was visually estimated or tool-extracted. Approximate color values must be labeled approximate. Never invent font family names from appearance alone; use “serif-like”, “geometric sans”, etc. unless a font is identified.

For each asset, capture the fields defined in `references/asset-governance.md`.

## 7. Reputation and competitors
Only include public reviews and competitor analysis when relevant to the requested depth and commercial decision. Competitors must share a meaningful service, audience, geography, or positioning dimension. Record the basis for comparison.

## 8. Opportunity scoring
Use `references/opportunity-model.md`. Rank opportunities by evidence strength, customer impact, and feasibility. Do not use fake numerical ROI.

## 9. Final QA
Run `tests/quality-checklist.md`. If any critical check fails, downgrade the report status or mark it partial.

## 10. Handoff and persistence
Persist:
- final Markdown;
- final JSON;
- asset manifest;
- source ledger;
- open questions;
- run metadata.

Emit a handoff event only if the OpenBot runtime supports it. Do not send a WhatsApp message from this Skill.

## Re-runs and updates
When new input arrives:
- compare new claims against prior claims;
- keep prior versions;
- update only affected sections;
- mark superseded claims instead of deleting them;
- record why the new evidence changes confidence or conclusion.
