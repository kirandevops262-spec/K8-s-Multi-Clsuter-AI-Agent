Act as a Principal Engineer performing a production readiness review.

Do not modify code initially.

Inspect the complete repository.

Evaluate:

Architecture
Security
AWS IAM
EKS RBAC
OpenSearch integration
Kubernetes integration
Prometheus integration
Agent architecture
LangGraph
RAG
Frontend
Backend
PostgreSQL
InsForge
Authentication
Authorization
Secrets
Logging
Monitoring
Testing
Performance
Failure handling
Retries
Timeouts
Circuit breakers
Rate limiting
Audit logging
Deployment
Disaster recovery

Specifically test the requirement:

"7 EKS clusters must be independently selectable and troubleshootable."

Verify:

EKS-1 -> OpenSearch-1
EKS-2 -> OpenSearch-2
...
EKS-7 -> OpenSearch-7

Verify that cluster isolation cannot be bypassed.

Verify that an unauthorized user cannot query another cluster.

Verify that the AI cannot access arbitrary AWS accounts.

Verify that the AI cannot execute arbitrary Kubernetes commands.

Verify that the AI cannot perform destructive actions.

Verify that OpenSearch failures do not crash the AI backend.

Verify that Kubernetes API failures do not crash the AI backend.

Verify that AI provider failures are handled gracefully.

Verify that no raw logs are unnecessarily sent to PostgreSQL.

Produce:

PRODUCTION_READINESS_REPORT.md

with:


Critical issues
High issues
Medium issues
Low issues
Security issues
Performance issues
Reliability issues
Recommended fixes


Only after producing the report, implement fixes for Critical and High issues.
Run the complete test suite again.