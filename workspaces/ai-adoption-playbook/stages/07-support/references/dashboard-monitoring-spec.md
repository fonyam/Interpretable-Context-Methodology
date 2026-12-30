# Dashboard and Monitoring Spec

Define what healthy looks like for each live workflow.

## Health Metrics

Choose from:
- Run success rate and failure count.
- Processing time or latency.
- Queue or volume backlog.
- Human review and approval turnaround.
- Guardrail triggers and blocked actions.
- Cost per run.

## Thresholds

Set warning and critical thresholds from targets and baseline. Explain how each threshold was derived.

## Data Sources

Name source system, access method, refresh frequency, and owner for every metric.

## Alerting

Route critical alerts to the named owner with severity and response time. Avoid alerts without an owner.
