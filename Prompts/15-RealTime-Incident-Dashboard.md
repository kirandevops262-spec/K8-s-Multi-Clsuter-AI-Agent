Implement realtime incident updates.

When an incident is detected:

Frontend should update without refresh.

Display:

cluster
severity
incident title
status
detected_at
affected workloads
root cause
confidence

Use InsForge realtime where appropriate.

Implement:

incident_created
incident_updated
investigation_started
investigation_completed
collector_alert
log_ingestion_gap

Do not expose sensitive tool inputs through realtime events.