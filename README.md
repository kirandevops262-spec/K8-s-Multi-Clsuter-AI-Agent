# K8s Multi-Cluster AI Agent

An AI-powered SRE/DevOps platform for multi-cluster Kubernetes observability, incident investigation, and root cause analysis.

## Architecture Overview

```
┌──────────────────┐
│       USER       │
│   SRE / DEVOPS   │
└────────┬─────────┘
         │
         ▼
┌────────────────────────┐
│     NEXT.JS FRONTEND   │
│                        │
│ Cluster Dashboard      │
│ Log Explorer           │
│ AI Chat                │
│ Incident Dashboard     │
│ RCA                    │
└───────────┬────────────┘
            │
            ▼
┌────────────────────────┐
│       INSFORGE         │
│                        │
│ Auth                   │
│ PostgreSQL             │
│ Realtime               │
│ Vector Store           │
│ AI Gateway             │
└───────────┬────────────┘
            │
            ▼
┌────────────────────────┐
│     FASTAPI BACKEND    │
│                        │
│ AuthZ                  │
│ Cluster Router         │
│ Tool Registry          │
│ Audit                  │
└───────────┬────────────┘
            │
            ▼
┌───────────────────────────┐
│      LANGGRAPH AGENT      │
│                           │
│ Planner                   │
│ Investigation             │
│ Correlation               │
│ RCA                       │
│ RAG                       │
└────────────┬──────────────┘
             │
 ┌───────────┼─────────────────────┐
 │           │                     │
 ▼           ▼                     ▼
┌──────────────┐            ┌──────────────┐      ┌─────────────┐
│ OpenSearch   │            │ Kubernetes   │      │ Prometheus  │
│ Tool         │            │ Tool         │      │ Tool        │
└──────┬───────┘            └──────┬───────┘      └──────┬──────┘
       │                           │                     │
       ▼                           ▼                     ▼
┌─────────────────────────────────────────────────────┐
│                   AWS ENVIRONMENT                    │
│                                                     │
│ Account 1   Account 2   Account 3 ... Account 7   │
│    │            │           │             │         │
│   EKS          EKS         EKS           EKS       │
│    │            │           │             │         │
│ Fluentd      Fluentd     Fluentd       Fluentd     │
│    │            │           │             │         │
│ OpenSearch   OpenSearch  OpenSearch    OpenSearch  │
└─────────────────────────────────────────────────────┘
```

## AI Investigation Flow

```
USER
  │
  ▼
"Why is payment-api failing?"
  │
  ▼
AUTHENTICATE
  │
  ▼
AUTHORIZE CLUSTER
  │
  ▼
RESOLVE EKS-PROD
  │
  ▼
DETERMINE TIME RANGE
  │
  ▼
┌──────────────────────┐
│ Investigation Planner│
└──────────┬───────────┘
           │
 ┌─────────┼─────────────┐
 ▼         ▼             ▼
Logs       Pods        Metrics
  │         │             │
  ▼         ▼             ▼
OpenSearch  K8s API    Prometheus
  │         │             │
  └─────────┼─────────────┘
            ▼
       CORRELATION
            │
            ▼
        RAG SEARCH
            │
            ▼
      ROOT CAUSE
            │
            ▼
       EVIDENCE
            │
            ▼
  RECOMMENDATION
            │
            ▼
        USER
```

## Fluentd Failure Detection & Recovery Flow

```
Fluentd failure
      │
      ▼
Kubernetes detects failure
      │
      ├── Liveness probe
      ├── Restart policy
      └── DaemonSet reconciliation
      │
      ▼
Collector restarts
      │
      ▼
Persistent buffer protects pending logs
      │
      ▼
Prometheus detects restart
      │
      ▼
AI SRE Agent sees alert
      │
      ▼
Agent investigates
      │
      ├── Pod events
      ├── OOMKilled?
      ├── CPU?
      ├── Memory?
      ├── Buffer?
      ├── Node pressure?
      ├── OpenSearch?
      └── Log volume?
      │
      ▼
RCA
      │
      ▼
"SRE: Fluentd is OOMKilled because
 log volume increased 4.7x."
```

## Components

### Frontend (Next.js)
- **Cluster Dashboard** - Multi-cluster health overview
- **Log Explorer** - Unified log search across clusters
- **AI Chat** - Natural language incident investigation
- **Incident Dashboard** - Active incident tracking
- **RCA** - Root cause analysis visualization

### Insforge (Backend Services)
- **Auth** - Authentication & authorization
- **PostgreSQL** - Persistent storage
- **Realtime** - WebSocket connections for live updates
- **Vector Store** - Embeddings for RAG
- **AI Gateway** - LLM provider abstraction

### FastAPI Backend
- **AuthZ** - Fine-grained authorization
- **Cluster Router** - Multi-cluster request routing
- **Tool Registry** - Dynamic tool discovery
- **Audit** - Comprehensive audit logging

### LangGraph Agent
- **Planner** - Investigation strategy generation
- **Investigation** - Log, pod, metric collection
- **Correlation** - Cross-signal analysis
- **RCA** - Root cause determination
- **RAG** - Knowledge base retrieval

### Data Sources
- **OpenSearch** - Log aggregation & search
- **Kubernetes API** - Cluster state & events
- **Prometheus** - Metrics & alerting

## AWS Multi-Account Deployment

Supports 7 AWS accounts, each with:
- EKS cluster
- Fluentd DaemonSet for log collection
- OpenSearch domain for log storage

## Getting Started

```bash
# Install dependencies
npm install

# Start development servers
npm run dev
```

## Environment Variables

Create `.env.local` with:
```env
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_INSFORGE_URL=http://localhost:3001
```

## License

MIT