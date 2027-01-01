# Observability Platforms & APM

## Overview

Once telemetry is collected, platforms turn it into something teams can act on. This part covers APM, the reliability concepts built on top of telemetry (such as SLOs), monitoring from the user's side, and how to compare observability platforms.

## Goals

- Learn about different Observability platforms.
- Understand how we can choose the right solution based on our system.
- Understand what APM is and how it relates to observability.
- Learn some more Observability concepts: SLIs/SLOs/SLAs, error budgets, golden signals, RUM, and alerting.

## Outcome

The outcome of this part is a detailed markdown explaining the concepts you have learned in this part. Your markdown should also contain comparison between different Observability platforms.

In your markdown make sure there is an answer to the following questions:

1. What is APM (Application Performance Monitoring)? How does it relate to observability? What does a typical APM product show you?
2. Explain the difference between SLI, SLO, SLA, their relation and how observability helps with each of them
    - Explain the importance of each in depth.
    - What is an error budget, and how do teams use it?
3. What are KPIs? How do they relate to SLI, SLO and SLA? How do they differ?
4. What are golden signals? Explain each one of them. How do they compare to the RED metrics from the Signals part, and to the USE method?
5. What is Real User Monitoring (RUM)? What is synthetic monitoring? What can each tell you that the other can't?
6. Pick 3 RUM features, including Session Replay, and explain what each lets you see that backend telemetry doesn't.
7. What are alerts? Why are they important? What is an alert manager?
8. What are MTTD and MTTR, and how do good alerts and telemetry affect each?
9. Provide a list of at least 3 on-prem observability solutions and 3 cloud observability solutions that exist today with comparison between them.

### Links

- <https://opentelemetry.io/docs/concepts/observability-primer/>
- <https://www.atlassian.com/incident-management/kpis/sla-vs-slo-vs-sli>
- <https://sre.google/workbook/implementing-slos/>
- <https://www.dynatrace.com/news/blog/what-is-apm/>
- <https://www.dynatrace.com/knowledge-base/real-user-monitoring/>
- <https://www.elastic.co/what-is/synthetic-monitoring>
- <https://www.elastic.co/docs/solutions/observability/synthetics>
- <https://www.elastic.co/docs/solutions/observability/infra-and-hosts/universal-profiling>
- <https://logz.io/learn/observability-tools-platforms-guide>
- <https://signoz.io/comparisons/dynatrace-vs-appdynamics/>
- <https://www.dynatrace.com/knowledge-base/golden-signals/>
- <https://www.brendangregg.com/usemethod.html>
- <https://www.atlassian.com/incident-management/kpis/common-metrics>
- [Chapter 12](../assets/observability-engineering-achieving-production.pdf)
- [Chapter 13](../assets/observability-engineering-achieving-production.pdf)
- [Chapter 15](../assets/observability-engineering-achieving-production.pdf)
- [Chapter 19](../assets/observability-engineering-achieving-production.pdf)
