Implement secure multi-account AWS integration.

There are 7 AWS accounts.

The AI platform runs outside those workload accounts.

The architecture must use cross-account IAM AssumeRole.

Create an AWS account/cluster configuration abstraction.

Implement:

AWSRoleAssumer
EKSClientFactory
CloudWatchClientFactory
OpenSearchClientFactory

Requirements:

1. Never store AWS access keys.
2. Never hardcode account IDs.
3. Never hardcode role ARNs.
4. Use environment/database configuration.
5. Use temporary STS credentials.
6. Cache credentials only for their valid lifetime.
7. Validate target account and cluster before assuming a role.
8. Enforce allowlisted AWS accounts.
9. Enforce allowlisted EKS clusters.
10. Log audit metadata but never log credentials.
11. Handle AssumeRole failures safely.
12. Add connection timeout.
13. Add retry with exponential backoff.
14. Add circuit breaker behavior.
15. Add unit tests using mocks.

Create:

backend/app/services/aws/
backend/app/services/eks/
backend/app/services/opensearch/

