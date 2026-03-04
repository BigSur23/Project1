# Architecture and Flow Diagrams

## 1) System Architecture (Logical)

```mermaid
flowchart LR
    U["Engineer (CLI/IDE/Web)"] --> G["API Gateway"]
    G --> O["Orchestrator"]

    O --> P["Intake/Planner Agent"]
    O --> R["Retrieval Agent"]
    O --> RT["Semantic Router Service"]
    O --> GEN["Generator Agent"]
    O --> V["Validator Agent"]
    O --> RV["Reviewer Agent"]
    O --> D["Deploy Guard Agent"]
    O --> T["Telemetry Agent"]

    R <--> VDB["Hybrid Vector DB (BM25 + Dense)"]
    GEN <--> LLM["vLLM Base + Multi-LoRA Adapters"]
    V --> SB["Ephemeral Sandbox Runner"]
    RV --> SCM["Git Provider / PR System"]
    D --> REL["Canary Release Controller"]
    T --> MON["Metrics + Dashboard + Alerts"]

    GEN <--> ART["Adapter Artifact Store"]
    RT <--> META["Metadata/Trace Store"]
    O <--> META
```

## 2) Development and Deployment Sequence

```mermaid
flowchart TD
    S1["Step 1: Secrets/PII Scan"] --> S2["Step 2: AST Chunk + VLM Text"]
    S2 --> S3["Step 3: Hybrid Index + Rerank"]
    S3 --> S4["Step 4: Incremental Hook Refresh"]
    S4 --> S9["Step 9: Sandbox + CI + PR Guardrails"]
    S9 --> S5["Step 5: JSONL Dataset Build"]
    S5 --> S6["Step 6: QLoRA Train + Version"]
    S6 --> S8["Step 8: Router Training/Deploy"]
    S8 --> S7["Step 7: vLLM Multi-LoRA Serving"]
    S7 --> S10["Step 10: Monitoring + Refresh/Retrain Policy"]
```

## 3) Runtime Request Flow

```mermaid
sequenceDiagram
    participant Dev as Engineer
    participant Or as Orchestrator
    participant Pl as Planner Agent
    participant Re as Retrieval Agent
    participant Rt as Router
    participant Lm as vLLM+Adapter
    participant Va as Validator Agent
    participant Sb as Sandbox/CI
    participant Pr as PR System
    participant Dg as Deploy Guard
    participant Te as Telemetry

    Dev->>Or: Submit coding request
    Or->>Pl: Classify task + risk policy
    Pl-->>Or: Execution plan
    Or->>Re: Retrieve + rerank context
    Re-->>Or: Context pack
    Or->>Rt: Predict adapter route
    Rt-->>Or: Adapter/base decision
    Or->>Lm: Generate patch + tests
    Lm-->>Or: Candidate diff
    Or->>Va: Validate candidate
    Va->>Sb: Apply patch + run checks/tests
    Sb-->>Va: Pass/fail report
    Va-->>Or: Validation result
    alt Tests pass
        Or->>Pr: Create PR with evidence
        Pr-->>Dev: Review required
        Dev->>Dg: Approve for canary
        Dg-->>Dev: Canary outcome/promote
    else Tests fail
        Or-->>Dev: Failure report with diagnostics
    end
    Or->>Te: Emit full trace + metrics
```

## 4) Multi-Agent Coordination Flow

```mermaid
flowchart TD
    A1["Agent 1: Intake/Planner"] --> A2["Agent 2: Retrieval"]
    A2 --> A3["Agent 3: Generator"]
    A3 --> A4["Agent 4: Validator"]
    A4 -->|Pass| A5["Agent 5: Reviewer"]
    A4 -->|Fail| A1
    A5 --> A6["Agent 6: Deploy Guard"]
    A1 --> A7["Agent 7: Telemetry"]
    A2 --> A7
    A3 --> A7
    A4 --> A7
    A5 --> A7
    A6 --> A7
```

## 5) High-Risk Workflow (Approach C Controls)

```mermaid
flowchart TD
    H0["High-risk request detected"] --> H1["Enforce strict policy bundle"]
    H1 --> H2["Dual evidence retrieval requirement"]
    H2 --> H3["Two-pass generation with consistency check"]
    H3 --> H4["Expanded static/security test suite"]
    H4 --> H5{"All gates pass?"}
    H5 -->|No| H6["Reject and return diagnostics"]
    H5 -->|Yes| H7["Mandatory senior reviewer approval"]
    H7 --> H8["Canary with tighter abort thresholds"]
    H8 --> H9["Promote or rollback"]
```
