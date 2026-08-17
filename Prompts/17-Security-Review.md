Perform a full security review.

Threat model:

1. Prompt injection
2. Tool injection
3. SSRF
4. Credential theft
5. Cross-account AWS access
6. Unauthorized cluster access
7. OpenSearch endpoint abuse
8. Kubernetes privilege escalation
9. SQL injection
10. XSS
11. CSRF
12. Broken access control
13. Sensitive data leakage
14. Log injection
15. RAG poisoning
16. Excessive agent permissions
17. Excessive tool execution
18. Denial of service
19. Secrets exposure
20. AI hallucination

Create SECURITY.md containing:

Threat
Risk
Mitigation
Implementation
Test

Verify:

- no secrets in source
- no AWS keys
- no unrestricted URLs
- no arbitrary kubectl execution
- no cluster-admin
- no unrestricted OpenSearch queries
- result limits
- request limits
- timeout
- audit logging
- RBAC
- least privilege