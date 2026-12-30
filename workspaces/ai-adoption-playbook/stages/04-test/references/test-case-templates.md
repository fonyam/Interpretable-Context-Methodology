# Test Case Templates

## Standard Case

| Field | Value |
|-------|-------|
| ID | TC-### |
| Acceptance criterion | |
| Input | |
| Expected output | |
| Actual output | |
| Result | Pass / Fail |
| Evidence | |

## Edge Cases

- Empty or missing input.
- Very long or malformed input.
- Unusual but valid client terminology.
- Restricted or sensitive data present.
- Missing integration or tool response.

## Failure Cases

- Model returns low confidence.
- Tool or API fails or times out.
- Approval is rejected.
- Output violates a guardrail.

## Rule

Every acceptance criterion needs at least one standard case, and every workflow needs edge and failure cases.
