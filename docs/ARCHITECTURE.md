# ENIGMA – Technical Architecture
## Architecture Document v1.0

**Product**: ENIGMA — Enterprise Next-gen Integration Generic Migration Architecture
**Owner**: Wipro Integration CoE — Architecture Team
**Version**: 1.0.0
**Date**: April 2026

---

## 1. Architecture Overview

ENIGMA follows a **layered, microservices-based architecture** deployed on Kubernetes. The system is divided into five horizontal layers:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  LAYER 5 — Presentation Layer                                                │
│  React SPA  |  REST API clients  |  CI/CD Webhook consumers                 │
├──────────────────────────────────────────────────────────────────────────────┤
│  LAYER 4 — API Gateway Layer                                                 │
│  Kong Gateway  |  WebSocket Hub  |  Auth (JWT/OIDC)  |  Rate Limiting       │
├──────────────────────────────────────────────────────────────────────────────┤
│  LAYER 3 — Core Services Layer                                               │
│  Project Svc | Discovery Svc | Assessment Svc | Migration Svc               │
│  Mapping Svc | Generation Svc | Testing Svc | Deployment Svc                │
│  Documentation Svc | Notification Svc | Audit Svc                           │
├──────────────────────────────────────────────────────────────────────────────┤
│  LAYER 2 — Connector Framework Layer                                         │
│  Connector Registry | SDK Runtime | MuleSoft Connector | SAP BTP Connector  │
│  Azure Connector (Beta) | Custom Connectors (SDK)                           │
├──────────────────────────────────────────────────────────────────────────────┤
│  LAYER 1 — Data & Infrastructure Layer                                       │
│  PostgreSQL | Redis | Kafka | Elasticsearch | Object Storage | Vault        │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. System Context

```
                          ┌──────────────────────────┐
                          │         ENIGMA           │
                          │   Migration Platform     │
                          └──────────┬───────────────┘
                                     │
          ┌──────────────────────────┼───────────────────────────┐
          │                          │                           │
    ┌─────▼─────┐            ┌───────▼───────┐           ┌──────▼──────┐
    │  Source   │            │    Target     │           │  External   │
    │ Platform  │            │   Platform    │           │  Services   │
    │(MuleSoft) │            │  (SAP BTP)    │           │             │
    └─────┬─────┘            └───────┬───────┘           │ • CI/CD     │
          │                          │                   │ • Vault     │
          │ Harvest                  │ Deploy            │ • SSO/OIDC  │
          │ APIs, REST               │ APIs, REST        │ • Confluence│
          └──────────────────────────┘                   └─────────────┘

    ┌────────────┐   ┌────────────┐   ┌──────────────┐
    │  Migration │   │  Project   │   │ Docs/Reports │
    │  Architects│   │  Managers  │   │  Consumers   │
    └────────────┘   └────────────┘   └──────────────┘
         │                │                  │
         └────────────────▼──────────────────┘
                     ENIGMA Web UI
                    (React SPA / SSO)
```

---

## 3. Microservices Inventory

| Service | Responsibility | Tech Stack | Port |
|---------|---------------|-----------|------|
| **project-service** | Project CRUD, phase management, milestones | Spring Boot 3 | 8001 |
| **discovery-service** | Orchestrate artifact harvest via connectors | Spring Boot 3 | 8002 |
| **assessment-service** | Complexity scoring, effort estimation | Spring Boot 3 + Python ML | 8003 |
| **ir-service** | IR storage, versioning, traceability | Spring Boot 3 | 8004 |
| **mapping-service** | Mapping rules, auto-suggest, studio API | Spring Boot 3 | 8005 |
| **generation-service** | Code generation from IR + rules | Spring Boot 3 | 8006 |
| **testing-service** | Test generation, execution, result reporting | Spring Boot 3 | 8007 |
| **deployment-service** | Pipeline management, environment promotion | Spring Boot 3 | 8008 |
| **documentation-service** | Auto-doc generation, Confluence push | Spring Boot 3 | 8009 |
| **connector-registry** | Connector lifecycle, hot-load, health | Spring Boot 3 | 8010 |
| **notification-service** | Email, Slack, Teams notifications | Node.js | 8011 |
| **audit-service** | Immutable audit log ingestion and query | Spring Boot 3 | 8012 |
| **ai-service** | ML mapping suggestions, code review | Python FastAPI | 8013 |
| **api-gateway** | Routing, auth, rate limiting, WebSocket | Kong | 8080 |

---

## 4. Data Architecture

### 4.1 Primary Datastore — PostgreSQL

```sql
-- Core project table
CREATE TABLE projects (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name          VARCHAR(255) NOT NULL,
  description   TEXT,
  source_platform_id UUID REFERENCES connectors(id),
  target_platform_id UUID REFERENCES connectors(id),
  phase         VARCHAR(50) NOT NULL DEFAULT 'DISCOVER',
  status        VARCHAR(50) NOT NULL DEFAULT 'ACTIVE',
  created_by    UUID REFERENCES users(id),
  created_at    TIMESTAMPTZ DEFAULT NOW(),
  updated_at    TIMESTAMPTZ DEFAULT NOW(),
  metadata      JSONB DEFAULT '{}'
);

-- Artifact manifest
CREATE TABLE artifacts (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id    UUID REFERENCES projects(id),
  name          VARCHAR(500) NOT NULL,
  type          VARCHAR(100) NOT NULL,  -- ArtifactType enum
  source_path   TEXT,
  raw_content   TEXT,
  checksum      VARCHAR(64),
  complexity_score DECIMAL(4,2),
  complexity_cat   VARCHAR(20),         -- Simple|Moderate|Complex|VeryComplex
  harvest_run_id   UUID,
  created_at    TIMESTAMPTZ DEFAULT NOW()
);

-- Intermediate Representation nodes (JSONB for flexibility)
CREATE TABLE ir_nodes (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id    UUID REFERENCES projects(id),
  artifact_id   UUID REFERENCES artifacts(id),
  node_type     VARCHAR(100) NOT NULL,
  name          VARCHAR(500),
  ir_data       JSONB NOT NULL,          -- Full IR node serialised
  source_ref    JSONB,                   -- Back-pointer to source artifact
  target_ref    JSONB,                   -- Forward-pointer to generated artifact
  version       INTEGER DEFAULT 1,
  created_at    TIMESTAMPTZ DEFAULT NOW()
);

-- Mapping rules
CREATE TABLE mapping_rules (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id    UUID,                    -- NULL = global rule
  source_type   VARCHAR(100),
  target_type   VARCHAR(100),
  rule_data     JSONB NOT NULL,
  confidence    DECIMAL(5,4),
  is_auto       BOOLEAN DEFAULT TRUE,
  approved_by   UUID REFERENCES users(id),
  approved_at   TIMESTAMPTZ,
  created_at    TIMESTAMPTZ DEFAULT NOW()
);

-- Generated artifacts
CREATE TABLE generated_artifacts (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id    UUID REFERENCES projects(id),
  ir_node_id    UUID REFERENCES ir_nodes(id),
  artifact_type VARCHAR(100),
  file_name     VARCHAR(500),
  content       TEXT,
  storage_path  TEXT,                    -- Object store path for large files
  generation_mode VARCHAR(20),           -- AUTO|ASSISTED|TEMPLATE
  review_status VARCHAR(20) DEFAULT 'PENDING',
  reviewed_by   UUID REFERENCES users(id),
  created_at    TIMESTAMPTZ DEFAULT NOW()
);

-- Audit log (append-only, never UPDATE or DELETE)
CREATE TABLE audit_log (
  id            BIGSERIAL PRIMARY KEY,
  project_id    UUID,
  actor_id      UUID,
  actor_type    VARCHAR(20),             -- USER|SYSTEM
  action        VARCHAR(200) NOT NULL,
  entity_type   VARCHAR(100),
  entity_id     UUID,
  before_state  JSONB,
  after_state   JSONB,
  ip_address    INET,
  timestamp     TIMESTAMPTZ DEFAULT NOW() NOT NULL
);
CREATE INDEX idx_audit_project ON audit_log(project_id, timestamp DESC);
CREATE INDEX idx_audit_actor   ON audit_log(actor_id, timestamp DESC);
```

### 4.2 Cache Layer — Redis

| Key Pattern | TTL | Contents |
|-------------|-----|----------|
| `project:{id}:summary` | 5 min | Project summary DTO |
| `connector:{id}:health` | 30 sec | Connector health status |
| `assessment:{project_id}` | 1 hr | Assessment report |
| `user:{id}:session` | 8 hr | User session token |
| `mapping:auto:{hash}` | 24 hr | Auto-mapping suggestions cache |

### 4.3 Event Streaming — Kafka Topics

| Topic | Producer | Consumers | Description |
|-------|----------|-----------|-------------|
| `enigma.harvest.events` | discovery-service | assessment-service, audit-service | Artifact harvested |
| `enigma.assessment.complete` | assessment-service | project-service, notification-service | Assessment finished |
| `enigma.ir.created` | ir-service | mapping-service, generation-service | IR node created |
| `enigma.generation.complete` | generation-service | testing-service, audit-service | Artifact generated |
| `enigma.test.results` | testing-service | deployment-service, notification-service | Test execution done |
| `enigma.deployment.events` | deployment-service | documentation-service, notification-service | Deploy stage event |
| `enigma.audit.entries` | all services | audit-service | Immutable audit entries |

### 4.4 Object Storage — S3-Compatible

```
enigma-artifacts/
  {project_id}/
    harvest/
      {run_id}/
        manifest.json
        artifacts/
          {artifact_id}.{ext}
    generated/
      {wave}/{artifact_id}/
        {filename}.{ext}
    reports/
      discovery-report-{date}.pdf
      assessment-report-{date}.pdf
    test-data/
      {artifact_id}/
        input-samples/
        expected-outputs/
```

---

## 5. Connector Architecture (Plugin Model)

```
┌─────────────────────────────────────────────────────┐
│              Connector Registry Service              │
│                                                     │
│  ┌─────────────────────────────────────────────┐   │
│  │           Connector Plugin Manager           │   │
│  │  • Hot-load JARs / NPM packages             │   │
│  │  • Version management                       │   │
│  │  • Health monitoring (30s interval)         │   │
│  └──────────────┬──────────────────────────────┘   │
│                 │                                   │
│  ┌──────────────▼───────────────────────────────┐  │
│  │         Connector Plugin Interface            │  │
│  │  ISourceConnector | ITargetConnector          │  │
│  └──────┬───────────────────────────────┬───────┘  │
│         │                               │          │
│  ┌──────▼──────┐               ┌────────▼──────┐   │
│  │  MuleSoft   │               │   SAP BTP     │   │
│  │  Connector  │               │  Connector    │   │
│  │  v1.2.0     │               │  v1.1.0       │   │
│  └─────────────┘               └───────────────┘   │
│                                                     │
│  ┌─────────────┐               ┌───────────────┐   │
│  │Azure Connec.│               │ Custom (SDK)  │   │
│  │  v0.9 BETA  │               │  Any Platform │   │
│  └─────────────┘               └───────────────┘   │
└─────────────────────────────────────────────────────┘
```

### Connector Loading Protocol
1. Admin uploads connector JAR/package to Object Store
2. Connector Registry validates SDK interface compliance
3. SHA-256 checksum verified against signed manifest
4. Connector loaded into isolated ClassLoader / container
5. Health-check endpoint polled; status published to Redis
6. Connector available for project configuration

---

## 6. Security Architecture

```
Internet
    │
    ▼
[WAF / DDoS Protection]
    │
    ▼
[Load Balancer — TLS Termination]
    │
    ▼
[Kong API Gateway]
    │  JWT validation (OIDC)
    │  Rate limiting (per tenant)
    │  Request logging → Kafka
    │
    ▼
[Core Services] ──── mTLS ──── [Connector Framework]
    │
    ├── [PostgreSQL] — TLS + encrypted at rest
    ├── [Redis]      — AUTH + TLS
    ├── [Kafka]      — SASL/TLS
    └── [HashiCorp Vault] — all secrets; no env-var credentials
```

### Secret Handling Flow
```
User enters source credentials in UI
    │
    ▼ (HTTPS / TLS 1.3)
API Gateway — stripped from logs
    │
    ▼
project-service
    │
    ▼ Vault API
HashiCorp Vault → stores as secret/enigma/{project_id}/source-creds
    │               returns secret_ref_id only
    ▼
Connector receives secret_ref_id — fetches at runtime, never persisted
```

---

## 7. Deployment Architecture (Kubernetes)

```
Kubernetes Cluster
├── Namespace: enigma-system
│   ├── api-gateway          (3 replicas, HPA: 2–10)
│   ├── project-service      (2 replicas, HPA: 1–5)
│   ├── discovery-service    (2 replicas, HPA: 1–8)
│   ├── assessment-service   (2 replicas, HPA: 1–5)
│   ├── ir-service           (2 replicas, HPA: 1–5)
│   ├── mapping-service      (2 replicas, HPA: 1–5)
│   ├── generation-service   (3 replicas, HPA: 1–10)
│   ├── testing-service      (3 replicas, HPA: 1–10)
│   ├── deployment-service   (2 replicas, HPA: 1–5)
│   ├── documentation-service(1 replica,  HPA: 1–3)
│   ├── connector-registry   (2 replicas)
│   ├── notification-service (2 replicas)
│   ├── audit-service        (2 replicas)
│   └── ai-service           (2 replicas, GPU node pool)
│
├── Namespace: enigma-data
│   ├── postgresql           (StatefulSet, 3 nodes — primary + 2 replicas)
│   ├── redis                (StatefulSet, 3 nodes — sentinel mode)
│   ├── kafka                (StatefulSet, 3 brokers + ZooKeeper)
│   └── elasticsearch        (StatefulSet, 3 nodes)
│
└── Namespace: enigma-infra
    ├── vault                (HA mode, 3 replicas)
    ├── keycloak             (2 replicas)
    └── minio                (4 nodes, distributed mode)
```

### Infrastructure as Code
All Kubernetes manifests managed via **Helm charts** in `infrastructure/helm/`.
Environment promotion: GitOps via **ArgoCD** — git is the single source of truth.

---

## 8. Observability Stack

```
Services
  │── OpenTelemetry SDK (traces, metrics, logs)
  │
  ├── Jaeger          ← Distributed tracing
  ├── Prometheus      ← Metrics scraping (15s interval)
  ├── Grafana         ← Dashboards (operational + migration analytics)
  ├── Loki            ← Log aggregation
  └── PagerDuty       ← Alerting (SLA breach, error spikes)
```

**Key Dashboards**:
- Platform Health (service uptime, error rates, latency p50/p95/p99)
- Migration Progress (per-project pipeline status)
- Connector Health (active connections, harvest throughput)
- AI Service Performance (mapping suggestion accuracy, latency)
- Audit Activity (actions/hour, anomaly detection)

---

## 9. API Design Conventions

All ENIGMA APIs follow **REST** conventions with OpenAPI 3.1 documentation.

### Base URL
```
https://enigma.{tenant}.wipro.com/api/v1/
```

### Key Endpoints

```
# Project Management
POST   /projects                         Create project
GET    /projects                         List projects (paginated)
GET    /projects/{id}                    Get project details
PATCH  /projects/{id}/phase              Advance phase
GET    /projects/{id}/pipeline           Get full pipeline status

# Discovery
POST   /projects/{id}/harvests           Start harvest run
GET    /projects/{id}/harvests/{runId}   Harvest run status
GET    /projects/{id}/artifacts          List harvested artifacts

# Assessment
POST   /projects/{id}/assessment         Trigger assessment
GET    /projects/{id}/assessment         Get assessment report
GET    /projects/{id}/assessment/waves   Get suggested migration waves

# IR
GET    /projects/{id}/ir                 List IR nodes
GET    /projects/{id}/ir/{nodeId}        Get IR node
PUT    /projects/{id}/ir/{nodeId}        Update IR node (manual edit)

# Mapping
GET    /projects/{id}/mappings           List mappings
POST   /projects/{id}/mappings/auto      Trigger auto-mapping
PUT    /projects/{id}/mappings/{id}      Update mapping rule
POST   /projects/{id}/mappings/validate  Validate all mappings

# Code Generation
POST   /projects/{id}/generation         Start generation run
GET    /projects/{id}/generation/{runId} Generation status
GET    /projects/{id}/artifacts/generated List generated artifacts

# Testing
POST   /projects/{id}/tests/generate     Generate test suite
POST   /projects/{id}/tests/execute      Execute tests
GET    /projects/{id}/tests/results      Get test results

# Deployment
POST   /projects/{id}/deployments        Create deployment pipeline
GET    /projects/{id}/deployments/{id}   Deployment status
POST   /projects/{id}/deployments/{id}/promote  Promote to next env
POST   /projects/{id}/deployments/{id}/rollback Rollback

# Connectors
GET    /connectors                       List registered connectors
POST   /connectors                       Register connector
GET    /connectors/{id}/health           Connector health
POST   /connectors/{id}/test             Test connection config
```

### WebSocket (Real-time)
```
ws://enigma.{tenant}.wipro.com/ws/projects/{id}/events
```
Streams: harvest progress, generation progress, test execution, deployment stages.

---

## 10. Disaster Recovery

| Scenario | RPO | RTO | Strategy |
|----------|-----|-----|---------|
| Single pod failure | 0 | < 30 sec | Kubernetes self-healing |
| AZ failure | < 5 min | < 15 min | Multi-AZ deployment |
| Region failure | < 1 hr | < 4 hr | Cross-region PostgreSQL replication + DNS failover |
| Data corruption | < 1 hr | < 4 hr | Point-in-time PostgreSQL restore |
| Connector compromise | 0 | < 1 hr | Connector hot-disable + rollback |

**Backup Schedule**:
- PostgreSQL: Continuous WAL streaming + daily full backup (30-day retention)
- Object Storage: Versioned buckets + cross-region replication
- Vault: Encrypted snapshots every 6 hours

---

*End of ENIGMA Technical Architecture v1.0*
