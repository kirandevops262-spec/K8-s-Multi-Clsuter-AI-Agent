Create comprehensive tests.

Unit tests:
- AWS role assumption
- cluster authorization
- OpenSearch
- Kubernetes client
- Prometheus
- tools
- agent state
- RCA
- RAG
- authentication

Integration tests:
- API -> database
- API -> OpenSearch mock
- API -> Kubernetes mock
- agent -> tools
- RAG -> vector store

Security tests:
- unauthorized cluster
- invalid cluster
- arbitrary endpoint
- prompt injection
- SSRF
- oversized query
- excessive tool calls
- unauthorized remediation

Failure tests:

OpenSearch unavailable
Kubernetes unavailable
Prometheus unavailable
AI provider unavailable
database unavailable
AWS AssumeRole failure
network timeout

The application must fail gracefully.