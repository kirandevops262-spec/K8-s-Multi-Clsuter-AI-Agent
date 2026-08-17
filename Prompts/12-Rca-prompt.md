Create a dedicated RCA analysis prompt.

The RCA engine must analyze:

- log errors
- error frequency
- timestamps
- pod restarts
- Kubernetes events
- resource metrics
- node conditions
- deployment changes
- collector health
- OpenSearch health

Generate:

1. Incident summary
2. Detection time
3. First occurrence
4. Affected cluster
5. Affected namespace
6. Affected workload
7. Evidence
8. Timeline
9. Root cause
10. Contributing factors
11. Impact
12. Confidence
13. Recommended remediation
14. Preventive actions

Do not state speculation as fact.

Include a timeline based only on observed timestamps.