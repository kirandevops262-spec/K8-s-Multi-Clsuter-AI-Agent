Implement observability for the AI SRE Agent itself.

Expose:

/metrics

Track:

API request count
API latency
API errors
AI request count
AI latency
AI errors
tool calls
tool latency
tool failures
OpenSearch requests
OpenSearch latency
Kubernetes API latency
Prometheus latency
RAG searches
investigation duration
investigation failures
cluster health
collector health
log ingestion gaps

Use structured JSON logging.

Every request must have:

request_id
user_id
cluster_id when applicable
operation
duration
status

Never log:
passwords
tokens
AWS credentials
session secrets
authorization headers
raw sensitive log content unless explicitly configured.