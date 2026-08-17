Implement Prometheus integration.

Create:

get_pod_cpu()
get_pod_memory()
get_node_cpu()
get_node_memory()
get_container_restarts()
get_network_metrics()
get_resource_pressure()

Requirements:

- Prometheus endpoint must come from trusted cluster configuration.
- Do not allow arbitrary user-supplied Prometheus URLs.
- Use read-only access.
- Add timeout.
- Add query limits.
- Prevent expensive/unbounded PromQL.
- Normalize responses.
- Add retries and circuit breaker.
- Add tests.

The agent should be able to correlate:
logs + Kubernetes state + Kubernetes events + metrics.