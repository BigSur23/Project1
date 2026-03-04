# High-Level Design (HLD)

## Objective
Enable engineers to submit natural-language coding requests and receive production-safe, test-validated pull requests with minimal manual effort, scoped to team-specific repositories and documentation.

## Architectural Principles
- Security-first ingestion and operation
- Retrieval before generation
- Human approval before production
- Progressive autonomy (low-risk first, high-risk guarded)
- Full traceability (inputs, model version, adapter version, evidence)

## Major Subsystems
1. `Knowledge Plane`
   - Source ingestion (code, docs, images)
   - AST chunking and metadata enrichment
   - Hybrid index (BM25 + dense)
2. `Training Plane`
   - Domain/task dataset builder
   - QLoRA training and evaluation
   - Adapter artifact registry and versioning
3. `Inference Plane`
   - Request planner
   - Retrieval and reranking
   - Router to adapter/base model
   - Patch generation
4. `Execution Plane`
   - Ephemeral sandbox execution
   - Static analysis and tests
   - PR assembly and reviewer evidence
5. `Release Plane`
   - Canary rollout controller
   - Rollback orchestrator
6. `Observability Plane`
   - Quality metrics
   - Latency/cost tracking
   - Refresh vs retrain decision engine

## Multi-Agent Responsibilities
1. `Intake/Planner Agent`
   - Classifies request type (bugfix, feature, migration, security-sensitive)
   - Selects execution mode and safety policy
2. `Retrieval Agent`
   - Builds top-k context set from hybrid search and rerank
3. `Generator Agent`
   - Produces patch options + test commands
4. `Validator Agent`
   - Executes checks/tests in isolated runtime
5. `Reviewer Agent`
   - Produces PR summary with rationale and linked evidence
6. `Deploy Guard Agent`
   - Enforces promotion gates and canary policies
7. `Telemetry Agent`
   - Evaluates precision@k, pass@k, route accuracy, drift, and cost

## Deployment Topology (Conceptual)
- Control services:
  - API Gateway
  - Orchestrator
  - Router service
- Data services:
  - Vector DB
  - Artifact/object storage
  - Metadata store
- Compute services:
  - vLLM base + Multi-LoRA workers
  - Sandbox runner pool
  - CI integration workers
- Monitoring:
  - Metrics collector + dashboard + alerting

## Non-Functional Targets
- p95 end-to-end response (non-cold load): `< 90s`
- Adapter warm switch: `< 500ms`
- Cold adapter fallback continuity: `< 2s to base response`
- Patch CI pass-rate SLO: `>= agreed baseline (per repo)`
- Full auditability: `100% request-to-PR trace coverage`

## Risks and Controls
- Adapter-cache eviction instability
  - Control: warm set pinning + miss-spike alerts
- Retrieval drift after repo evolution
  - Control: incremental hook-based reindex + weekly precision checks
- Unsafe automated merges
  - Control: hard human approval gate and protected branches
- Hallucinated edits from weak context
  - Control: rerank + citation requirement + test-verification policy
