# Brief for TAIGA: generate Step 1 filters from a plain brief

**Ask (from the client):** in standalone benchmarking Step 1, opening each filter, searching and ticking values one
by one is painful. Let the practitioner type a short brief (industry, function, region) and get the whole filter set
filled in, then review, edit and run the count as today.

**Reference implementation:** SBC Benchmarking Studio (github.com/hsp556/sbc-benchmarking-studio, `planner/planner.mjs`),
live at www.tpdocgenai.com/benchmarkingStudio. Its prompt, validation and Prowess two-step pick are proven; port the
ideas, not the code. Paths below are TAIGA's (`SB` = `apps/web/src/pages/standalone-benchmarking`,
`ES` = `services/entity-service/src/benchmarking`, `GW` = `services/llm-gateway/src/llm`). Verify line numbers on main.

## What to build

### 1. Endpoint: `POST /api/v1/benchmarking/search-strategy/draft`
- Body: `{ brief: string (10-500), studyId }`. The source (Orbis / Prowess / Capitaline) and financial year come from
  the study (`resolveJurisdictionStrategy`, `studyBenchmarkingSource`), not from the brief.
- New `SearchStrategyAiService` in `ES/`, modelled on `ES/activity-text-ai.service.ts` (`llmClient.complete({ intent,
  variables, metadata: { tenantId } })`).
- Returns a **draft only**, it changes nothing on the server:
  `{ draft: Partial<SearchStrategyConfig>, notes: { assumptions: string[], dropped: string[], model } }`.

### 2. LLM intent `benchmarking/search-strategy-draft`
- Register in `GW/prompt-registry.ts` (temperature 0, strict JSON), `ES/ai-cost/ai-cost-stages.ts` ('configure'
  stage) and `extraction/llm-mock.ts`. Size cap on `brief` via `enforceVariableCap`.
- **Orbis output:** `worldRegion`/`countries` (spelled as `WORLD_REGION_TREE`), NACE / US SIC / NAICS codes (1-4
  primary per scheme), 1-2 activity-text searches, assumptions.
- **Prowess output, two calls (as in the Studio):** (a) up to 12 words that CMIE product-group names would contain;
  the server shortlists matching names from the catalogue (≤ 400); (b) the model picks from that shortlist by exact
  name. This avoids the model inventing group names.
- Prompt rules to carry over (Studio `planner.mjs` system prompt): function drives the codes (distributor = trade
  codes, manufacturer = manufacturing, services = service codes; never mix unless the brief does); few primary codes,
  because codes and keywords are OR-ed and broad codes inflate the count; keyword syntax (lower-case and/or, complete
  brackets, no `*` inside quotes, avoid words with an everyday second meaning, < 180 chars); say what was assumed.
- Optional: the firm's saved searches for the jurisdiction (names + codes only) as style examples.

### 3. Server-side validation (output is untrusted)
- Codes must exist: NACE vs `ES/adapters/nace-rev2-labels.json`, NAICS 2022, SIC lists; regions vs the region tree;
  CMIE groups exact match vs `cmie-product-group-names.json`; NIC via the existing resolvers.
- Activity text through `parseActivityText` (same parser as the search, as `activity-text/refine` does).
- Anything rejected goes to `notes.dropped`, shown to the user. Never silently fixed.

### 4. The model never sets these
Financial thresholds, years, status, independence, account type, data-availability and the SBC 15-filter set stay as
the study / firm defaults already have them (`seedNewStudyConfig`). The draft only touches geography, industry codes,
keywords (and CMIE axes for India).

### 5. UI in Step 1
- A "Draft filters from a brief" box at the top of `SearchStrategyBuilder` (one text area + button).
- Preview sheet: the proposed filters grouped (Regions, NACE, SIC, NAICS, Keywords / CMIE groups) as removable chips
  with code labels (`lookupCodeName`), the assumptions and the dropped list, an "AI-drafted" badge like Filter 9.
- **Apply** = a pure `applyAiDraft(cfg, draft) => cfg` in `SB/` (same pattern as `applyIndustryPreset`,
  `applyTransactionPreset`), then `onConfigChange(backfillFilterOrder(...))`. Industry fields are replaced, everything
  else kept. The existing count / Boolean panel runs as today; every filter stays editable through the normal editor.
- Save as a saved search works unchanged.

### 6. Phase 2 (after phase 1 ships)
- Over-limit narrowing as a **suggestion button**, never automatic: codes OR keywords → codes AND keywords → a code in
  every classification AND keywords (proven in the Studio: 2,601 → 261, 51,451 → 985). Thresholds are never changed.
- Capitaline (`capitaline-screens.ts` reduced set) once its codes are in the catalogue.

## Rules
- Only the brief and the code catalogues go to the model. No Orbis / TP Catalyst / Prowess rows or counts (the Moody's
  order form restricts using TP Catalyst information with AI tools).
- Claude through llm-gateway only (ZDR). Never log prompt or response content; never cache raw responses. Not the
  OpenAI or Gemini paths.

## Done when
- Unit: `applyAiDraft` (replaces industry fields, keeps the rest, stamps filter order); service validation with
  `llm-mock` (bad codes, bad keyword syntax and invented CMIE names all land in `dropped`).
- E2E in `apps/web/e2e/regression/benchmarking-step1`: brief → preview → apply → count shown, for one Orbis and one
  Prowess study.
- Manual: 5 real briefs per source give a count within the limit or a useful narrowing suggestion; a TP manager
  signs off the codes.
