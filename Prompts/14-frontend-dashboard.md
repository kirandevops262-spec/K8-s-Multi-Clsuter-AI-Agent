Build the production-grade frontend.

Frontend:
Next.js
React
TypeScript
Tailwind CSS

Pages:

/login
/dashboard
/clusters
/clusters/[id]
/logs
/incidents
/incidents/[id]
/investigations
/runbooks
/settings

Dashboard must show:

7 EKS clusters

For each cluster:

Health
Collector status
OpenSearch status
Kubernetes status
Pod problems
Active incidents
Log ingestion status

Cluster page:

Cluster overview
Nodes
Namespaces
Pods
Events
Logs
Metrics
Collector health
AI investigation

Create a natural-language AI chat panel.

Example:

User:
Why is payment-api failing in production?

The UI should show:

Investigation status
Tools executed
Evidence
Timeline
Root cause
Confidence
Recommendations

Do not expose internal chain-of-thought.

Use loading states, errors, retries and empty states.

Do not hardcode cluster names.
Load clusters from the API.