Implement the OpenSearch integration.

Each EKS cluster maps to one OpenSearch environment.

Create an OpenSearch service with:

search_logs()
search_errors()
search_warnings()
search_pod_logs()
search_namespace_logs()
search_node_logs()
search_application_logs()
get_log_statistics()
detect_log_gap()

Requirements:

1. The user must select a cluster first.
2. Resolve cluster -> OpenSearch endpoint through the database.
3. Never allow the user to provide an arbitrary OpenSearch URL.
4. Only allow configured OpenSearch endpoints.
5. Use IAM authentication where supported.
6. Use TLS.
7. Validate certificates.
8. Use request timeouts.
9. Implement retry with exponential backoff.
10. Implement pagination.
11. Implement maximum result limits.
12. Prevent unbounded queries.
13. Prevent arbitrary OpenSearch DSL from being passed directly by users.
14. Sanitize filters.
15. Support time ranges.
16. Support namespace/pod/container/node/severity filters.
17. Return structured results.
18. Never send unlimited logs to the LLM.

Create tests for:
- successful search
- timeout
- OpenSearch unavailable
- malformed query
- huge result set
- invalid cluster
- unauthorized cluster
