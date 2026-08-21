# IAM Security Audit Findings

## Finding 1: Over-Permissive IAM Policy

### Description
The policy contains wildcard permissions.

### Evidence
Action: *
Resource: *

### Risk
Critical

### Impact
An identity with this policy may receive excessive permissions.

### Recommendation
Replace wildcard permissions with specific actions and resources following the least-privilege principle.