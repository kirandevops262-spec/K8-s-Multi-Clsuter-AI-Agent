Implement the Kubernetes read-only integration.

Create tools/services:

get_cluster_info()
get_pods()
get_pod_details()
get_pod_events()
get_deployments()
get_nodes()
get_node_conditions()
get_namespace_events()
get_container_restarts()
get_pod_status()

Requirements:

- Read-only Kubernetes access.
- Kubernetes RBAC.
- No delete.
- No patch.
- No update.
- No exec.
- No port-forward.
- No arbitrary kubectl command execution.
- Cluster must be selected from the authorized cluster registry.
- Validate every cluster request.
- Use bounded API calls.
- Implement timeouts.
- Implement retries.
- Return normalized structured data.

Create unit tests.

Document the required Kubernetes RBAC.