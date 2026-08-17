Create the AI agent tool layer.

Use strict typed tool schemas.

Tools:

list_clusters
get_cluster_health

search_logs
search_errors
search_warnings
search_pod_logs
search_namespace_logs
search_application_logs

get_pods
get_pod_details
get_pod_events
get_deployments
get_nodes
get_node_conditions

get_pod_cpu
get_pod_memory
get_node_cpu
get_node_memory

get_collector_health
get_collector_restarts
get_collector_buffer_status
detect_log_ingestion_gap

search_runbooks
search_known_issues
search_previous_incidents

analyze_incident
generate_rca

Every tool must:

1. Validate authenticated user.
2. Validate cluster authorization.
3. Validate input schema.
4. Enforce timeouts.
5. Enforce result limits.
6. Produce structured output.
7. Produce audit metadata.
8. Never expose credentials.
9. Never execute arbitrary commands.
10. Never perform destructive actions.

Create a ToolRegistry.

Create unit tests for every tool.