# Low-Level Design (LLD)

## 1) Request Contract

### Input Schema (conceptual)
- `request_id`: unique id
- `actor`: user/service identity
- `repo_targets`: one or more repositories
- `prompt`: natural language task
- `risk_level`: low/medium/high
- `mode`: suggest-only or patch+validate

### Output Schema (conceptual)
- `decision`: success/fail/needs-human-input
- `patch_set`: candidate diff(s)
- `test_results`: lint/static/unit/integration summary
- `evidence`: retrieved context references
- `model_trace`: base model + adapter version + router score

## 2) Agent-by-Agent LLD

### A. Intake/Planner Agent
- Inputs: user prompt + repo metadata + policy profile
- Processing:
  - Task classification
  - Risk scoring
  - Dependency scope estimation
- Outputs:
  - `execution_plan`
  - `required_context_types`
  - `policy_bundle`

### B. Retrieval Agent
- Inputs: plan, query terms, repo identifiers
- Processing:
  - BM25 retrieve
  - Dense retrieve
  - Cross-encoder rerank
  - Context pack assembly with token budgeting
- Outputs:
  - ranked context pack with source metadata

### C. Generator Agent
- Inputs: prompt + context pack + selected adapter
- Processing:
  - Build constrained generation prompt
  - Generate patch candidate(s)
  - Generate test command list
- Outputs:
  - `candidate_diff`
  - `verification_plan`

### D. Validator Agent
- Inputs: diff + verification plan + repo snapshot
- Processing:
  - Create ephemeral branch/container
  - Apply patch
  - Run static analysis
  - Run unit/integration tests
- Outputs:
  - pass/fail plus structured diagnostics

### E. Reviewer Agent
- Inputs: diagnostics + diff + sources
- Processing:
  - Summarize change intent
  - Attach evidence and test status
  - Produce PR description
- Outputs:
  - PR payload ready for reviewer

### F. Deploy Guard Agent
- Inputs: approved PR + release policy
- Processing:
  - Canary gating
  - Health verification
  - Promote or rollback
- Outputs:
  - release status event

### G. Telemetry Agent
- Inputs: end-to-end events
- Processing:
  - Compute precision@k, pass@k, route accuracy, latency, cost
  - Drift detection and trend evaluation
- Outputs:
  - weekly recommendation: refresh index or retrain adapters

## 3) State and Storage Design
- `Vector DB`: chunk vectors, sparse index terms, metadata filters
- `Artifact Store`: adapter weights, dataset snapshots, eval reports
- `Metadata Store`: request traces, execution stages, policy decisions
- `Metrics Store`: time-series telemetry and alert state

## 4) Routing Logic (deterministic + learned)
1. Compute route score from classifier on prompt + top-k context
2. If confidence below threshold, use base model path
3. If high-risk class, enforce stricter policy profile
4. If adapter cold:
   - begin async load
   - run base fallback path if SLA requires immediate response

## 5) Safety and Policy Gates
- Block if secrets scan status is stale or failed
- Block if retrieval evidence confidence below threshold for high-risk tasks
- Block if static analysis or tests fail
- Block direct production push under all conditions

## 6) Suggested Service Interfaces (conceptual)
- `POST /v1/plan`
- `POST /v1/retrieve`
- `POST /v1/generate`
- `POST /v1/validate`
- `POST /v1/review-pr`
- `POST /v1/release/canary`
- `GET /v1/metrics/decision`

## 7) Sequence Alignment to Your Corrected Order
1. Security and data readiness (Steps 1-4)
2. Safe patch path ready before adapters (Step 9)
3. Build/train adapters (Steps 5-6)
4. Router after adapters exist (Step 8)
5. Multi-LoRA serving after router and artifacts (Step 7)
6. Continuous governance (Step 10)
