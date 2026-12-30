# Safety and Compliance Test Checklist

Run for every build. Mark each item pass, fail, or not applicable with evidence.

## Guardrails

- [ ] Restricted actions are blocked or require approval.
- [ ] Low-confidence output goes to fallback or review.
- [ ] Prompt injection or untrusted input cannot escape boundaries.
- [ ] Logs capture actions and approvals.

## Privacy

- [ ] Only required data enters the workflow.
- [ ] Sensitive fields are not exposed in logs or prompts.
- [ ] Retention and deletion steps match policy.

## Regulatory

- [ ] Applicable industry controls from the playbook are tested.
- [ ] Required disclosures, records, or approvals exist.
- [ ] Vendor and data-residency constraints are met.

## Rule

Any failed critical item blocks sign-off until fixed or formally accepted with mitigation.
