# Multi-Agent AI Code Automation Platform (Design Only)

## Scope
This package defines design artifacts only. No implementation is included.

## Decision
- Target architecture: `Approach B` (Multimodal RAG + Domain-Adaptive QLoRA + Semantic Router)
- Foundation phase: `Approach A` components are built first (secure ingestion, indexing, CI sandbox path)
- High-risk paths: `Approach C` controls are applied for migrations and security-sensitive repositories

## Corrected Execution Sequence
The delivery order is:

1. `Step 1` Secrets and PII scan
2. `Step 2` AST chunking + VLM descriptions
3. `Step 3` Hybrid indexing + reranking
4. `Step 4` Incremental git-hook refresh
5. `Step 9` Sandbox + CI + PR approval path
6. `Step 5` JSONL dataset creation
7. `Step 6` QLoRA training + versioning
8. `Step 8` Semantic router
9. `Step 7` Multi-LoRA serving
10. `Step 10` Monitoring and retrain/refresh policy

## Multi-Agent Operating Model
- `Agent 1: Intake and Planner Agent`
  - Converts user request into structured task intent, constraints, and risk class
- `Agent 2: Retrieval Orchestrator Agent`
  - Performs hybrid retrieval, reranking, and context pack assembly
- `Agent 3: Code Generation Agent`
  - Uses base model + selected adapter to produce patch candidates and test commands
- `Agent 4: Validation Agent`
  - Runs static checks and test execution in isolated sandbox
- `Agent 5: Review and Explain Agent`
  - Creates PR rationale with traceable context references
- `Agent 6: Deployment Guard Agent`
  - Enforces canary and rollback gates with policy checks
- `Agent 7: Observability Agent`
  - Tracks quality, latency, cost, and drift; triggers refresh/retrain decisions

## Design Artifacts
- [01-High-Level-Design.md](/Users/manishsingh/Desktop/Projects/Project1/docs/multi-agent-design/01-High-Level-Design.md)
- [02-Low-Level-Design.md](/Users/manishsingh/Desktop/Projects/Project1/docs/multi-agent-design/02-Low-Level-Design.md)
- [03-Architecture-and-Flows.md](/Users/manishsingh/Desktop/Projects/Project1/docs/multi-agent-design/03-Architecture-and-Flows.md)
