# feature-engine

> **operator360 Feature Store Platform** — A centralised, validated, versioned feature registry and computation engine for fraud detection, built on SQLMesh, Flink, Kubeflow, and Kubernetes.

---

## What is this?

`feature-engine` is the infrastructure layer that powers fraud-detection feature computation for the `operator360` platform. It replaces scattered, redundant scripts across Flink jobs, SQL files, and Python notebooks with a single, validated, versioned registry and automated computation pipelines running on Kubernetes.

---

## Documentation

| Document | Description |
|---|---|
| [Plan & Pitch](docs/plan.md) | Executive summary, problem statement, and business value |
| [Architecture](docs/architecture.md) | System design, component map, data flow |
| [Repository Structures](docs/repo-structures.md) | Full directory layout for both repos |
| [Registry & Schema](docs/registry.md) | Feature registry design, YAML schema, feature ID conventions |
| [CLI](docs/cli.md) | Developer CLI reference — add, promote, deprecate, backfill |
| [Validation](docs/validation.md) | Three-layer validation architecture |
| [Executors](docs/executors.md) | SQL, Flink, PySpark, and ML executor design |
| [Implementation Plan](docs/implementation.md) | Phased delivery plan with milestones |

---

## Two-Repo Structure

| Repo | Purpose |
|---|---|
| `operator360-sqlmesh` | Standalone SQL macro library — 6 reusable computation patterns, no per-feature SQL |
| `operator360-feature-store` | Core application — registry, CLI, validators, executors, API, K8s service |

---

## Quick Start

```bash
# Install the CLI
pip install -e .

# Add a new feature (interactive)
feature add --interactive

# Add from file
feature add --from-file my_feature.yaml

# Promote a staging feature to PROD
feature promote bio_mfc_fraud_incidents_24h_v2

# Deprecate an old version
feature deprecate bio_mfc_fraud_incidents_24h_v1

# Backfill historical data
feature backfill --feature bio_mfc_fraud_incidents --from 2026-01-01 --to 2026-03-31

# Re-render all SQL queries from registry
feature render --all

# Run all validators
feature validate
```

---

## Key Design Invariants

These properties are guaranteed **by construction**, not by convention:

1. `update_window: "24hr"` is rejected — only `24h` is valid (schema enforcement)
2. A `feature_id` that does not match `{feature_name}_{window}_v{version}` is rejected
3. A v2 feature cannot be promoted to PROD while v1 is still STAGING
4. A feature listing a non-existent dependency cannot be added
5. Circular dependencies are caught at `feature add` time via Kahns algorithm
6. A STAGING feature never writes to a production domain table (automatic routing)
7. Rendered SQL queries are always in sync with the registry (CI enforces it)
8. A `risk_score` can only weight features that are PROD is_risk_feature=true

---

## Current Feature Inventory

| Domain | Count | Executor Types |
|---|---|---|
| `bio` | ~35 | sql, pyspark |
| `auth` | ~12 | sql, flink |
| `sustxn` | ~10 | sql |
| `work` | ~8 | sql, flink (source) |
| `hardware` | ~6 | sql, flink (source) |
| `document` | ~10 | sql |
| `risk` | ~9 | sql, python |
| **Total** | **~90** | |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Query engine | Trino + SQLMesh |
| Streaming | Apache Flink v2 (Kubernetes Operator, Application Mode) |
| ML execution | Kubeflow Pipelines |
| Orchestration | Apache Airflow (auto-generated DAGs) |
| Storage | Apache Iceberg / Parquet on S3 |
| Registry | YAML (Git-native, version controlled) |
| Service runtime | Kubernetes |
| API | FastAPI |
| Validation | jsonschema Draft7 + custom business rules |