Implement production-grade authentication and authorization.

Use InsForge Auth.

Roles:

admin
sre
devops
viewer

Permissions:

cluster:view
logs:view
metrics:view
events:view
incident:view
investigation:run
runbook:view
remediation:request
remediation:approve
admin:manage

Implement cluster-level access control.

Example:

User A:
PROD + STAGE

User B:
DEV only

User C:
All clusters

Every API request must enforce authorization.

Do not rely only on frontend authorization.

Backend authorization is mandatory.

Audit:
login
logout
cluster access
log searches
AI investigations
tool executions
remediation requests
approvals