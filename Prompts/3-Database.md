Implement the PostgreSQL database layer using InsForge.

Create migrations/schema for:

users
roles
permissions
clusters
aws_accounts
cluster_access
incidents
investigations
investigation_steps
alerts
runbooks
known_issues
agent_sessions
agent_messages
tool_executions
audit_logs

Requirements:

1. Use UUID primary keys.
2. Add created_at and updated_at.
3. Add foreign keys.
4. Add appropriate indexes.
5. Add unique constraints.
6. Never store raw Kubernetes logs in PostgreSQL.
7. Store only metadata and investigation results.
8. Store audit records for every agent tool execution.
9. Implement role-based access control.
10. Implement cluster-level authorization.
11. Design the schema for multi-account AWS.
12. Ensure users can only access clusters they are authorized to access.

Create:

backend/app/models/
backend/app/repositories/

Implement repository classes.

Add tests.

Document the schema in DATA_MODEL.md.