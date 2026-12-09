# Vectra Business Intelligence — v2.0.0

Senior-grade research Skill for the Vectra Sites lead-to-dossier workflow.

## Why the instructions are in English
The operational instructions use concise English imperatives to keep terminology consistent across agent runtimes and reduce ambiguity. All prospect-facing and Vectra business deliverables must be written in Brazilian Portuguese (`pt-BR`).

## Package layout
- `SKILL.md`: main agent instructions and operating contract.
- `workflows/`: ordered research pipeline.
- `references/`: methodology, confidence, asset governance, opportunity model, OpenBot runtime contract.
- `schemas/`: JSON output schema.
- `templates/`: dossier and asset manifest templates.
- `tests/`: quality gate and test cases.
- `examples/`: sample lead input.

## OpenBot compatibility
This package is intentionally runtime-agnostic because the exact OpenBot implementation and tool interfaces have not yet been established. The runtime contract specifies required capabilities without inventing tool names, APIs, or folder conventions.

Once OpenBot is initialized:
1. Confirm its exact Skill loading convention.
2. Map real search, browser, file, image, storage, and CRM tools to the runtime contract.
3. Convert sample events to actual runtime schemas.
4. Run the test suite.
5. Integrate Chatwoot/Evolution only after idempotency and duplicate-event handling are tested.

## Design choices
- Explicit staged workflow.
- Identity resolution before business enrichment.
- Bounded search strategy and stop conditions.
- Claim-level provenance and confidence.
- Separate facts, inferences, hypotheses, conflicts, and unknowns.
- Asset permission governance.
- Evidence-backed opportunity prioritization.
- JSON schema and quality gate.
- Idempotent integration contract.

## Important limitations
A Skill is an instruction package, not a browser or search engine. Research automation requires actual tools exposed by OpenBot. This package does not claim those tools already exist.
