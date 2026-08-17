Build a Fluentd/Fluent Bit reliability monitoring service.

The system must detect:

1. Fluentd pod not running.
2. CrashLoopBackOff.
3. OOMKilled.
4. Excessive restarts.
5. High memory.
6. High CPU.
7. Buffer growth.
8. Buffer overflow.
9. OpenSearch output failures.
10. Log ingestion gaps.
11. Missing logs from a node.
12. Missing logs from a namespace.
13. Abnormal log volume.
14. Collector scheduling failures.
15. Node pressure affecting collectors.

Implement:

get_collector_health()
get_collector_restarts()
get_collector_resource_usage()
get_collector_events()
get_collector_buffer_status()
detect_log_ingestion_gap()
detect_collector_anomaly()

The output must contain:

status
severity
cluster
node
pod
metric
observed_value
expected_value
evidence
timestamp
possible_causes

Do not automatically restart or delete anything.

This phase is READ ONLY.