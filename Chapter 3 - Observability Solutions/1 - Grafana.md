# Grafana

## Overview

Grafana is the visualization and dashboarding layer of our observability stack - it's where metrics, logs, and traces from our other tools actually get looked at side by side. Together with Grafana Labs' own backends it forms the **LGTM stack**. This part covers what Grafana is and how it's built, a high-level look at the LGTM stack, and two of its backends in more depth: Tempo and Pyroscope.

## Goals

- Understand what Grafana is, how it's built, and where it sits relative to the data sources it visualizes.
- Build a dashboard, and use the Grafana features that make PromQL panels dynamic and performant.
- Know what the LGTM stack is, and what Loki and Mimir each do at a high level.
- Understand how Tempo stores and queries traces, and its high-level architecture.
- Understand how Pyroscope keeps continuous profiling cheap enough for production, how it collects profiles, and how to read a flame graph.

## Outcome

### Grafana

1. What is Grafana, and what problem does it solve that looking at each data source's own UI doesn't?
2. What is a data source, and how does Grafana stay agnostic to where the underlying data (metrics, logs, traces) actually lives?
3. At a high level, how do Grafana's frontend and backend interact with a data source when a dashboard loads? Where do plugins fit in?
4. Build a dashboard on top of a Prometheus data source (ask your mentor which Grafana to use). Make it reusable with a dashboard variable, for example to pick the service. What did you visualize, and why did you pick each panel type?
5. What does `[$__rate_interval]` do, and why is it preferred over a hardcoded range like `[5m]` in a PromQL query on a Grafana dashboard?
6. What do the "Legend Format" and "Min Step" query options control, and when would you enable "Instant Query" on a panel?

### The LGTM Stack

1. At a high level, what are Loki and Mimir, and what problem does each one solve? How does Mimir relate to the Prometheus you learned about in the previous part?
2. How do the pieces of the LGTM stack fit together? Which component receives which signal, and where does Grafana come in?

### Tempo

1. How does Tempo store traces, and why does it use object storage instead of a database with full indexes? What trade-off does that create when you want to search for traces?
2. Which Tempo components does a trace pass through on its way in, and which ones answer a query? Where does the trace live at each stage?
3. What is TraceQL, and how does querying traces differ from querying metrics with PromQL? Write a TraceQL query that finds the slow spans of a single service.
4. What's the difference between Tempo's monolithic and microservices deployment modes, and when would you choose one over the other?
5. In the Collector part you found a way to get RED metrics out of traces. Tempo can do something similar on its own side. Which Tempo component does it, and what else can it generate from traces? When would you rather do it in Tempo, and when in the Collector?

### Pyroscope

1. You learned what continuous profiling is in Chapter 1. What does running a profiler continuously in production cost, and how does Pyroscope keep that overhead low enough to leave it on?
2. What is a flame graph, and how do you read one?
3. At a high level, how does Pyroscope collect profiling data from an application, and how does that data end up visualized in Grafana?

### Links

<details>
<summary>Curated reading</summary>

**Grafana**

- [Grafana Fundamentals](https://grafana.com/tutorials/grafana-fundamentals/)
- [Grafana Tutorials & Guides](https://grafana.com/tutorials/)
- [Grafana Learning Journeys](https://grafana.com/docs/learning-journeys/)
- [Query and Transform Data](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/query-transform-data/)
- [Dashboard Variables](https://grafana.com/docs/grafana/latest/dashboards/variables/)
- [Prometheus Template Variables](https://grafana.com/docs/grafana/latest/datasources/prometheus/template-variables/)
- [Grafana Architecture Explained](https://dev.to/favxlaw/grafana-architecture-explained-how-the-backend-and-data-flow-work-49d0)
- [High-Level Architecture (video)](https://www.youtube.com/watch?v=SRZlYjKBkPw)
- [Grafana Introduction in 10 Minutes (video)](https://www.youtube.com/watch?v=ow-eCngnfBQ)
- [What is Grafana & Architecture Explained (video)](https://www.youtube.com/watch?v=clPEhemPy2g)
- [Creating Visualizations with Grafana (video)](https://www.youtube.com/watch?v=051wmmDNJnc)
- [Grafana GitHub Repository](https://github.com/grafana/grafana)

**The LGTM Stack**

- [Grafana Labs Open-Source Stack](https://grafana.com/oss/)
- [Loki Overview](https://grafana.com/docs/loki/latest/get-started/overview/)
- [Mimir Documentation](https://grafana.com/docs/mimir/latest/)

**Tempo**

- [Grafana Tempo Overview](https://grafana.com/oss/tempo/)
- [Tempo Architecture](https://grafana.com/docs/tempo/latest/introduction/architecture/)
- [Deployment Modes](https://grafana.com/docs/tempo/latest/set-up-for-tracing/setup-tempo/plan/deployment-modes/)
- [TraceQL](https://grafana.com/docs/tempo/latest/traceql/)
- [Tempo Docs: Set Up for Tracing](https://grafana.com/docs/tempo/latest/set-up-for-tracing/)
- [Tempo Example Setups](https://grafana.com/docs/tempo/latest/set-up-for-tracing/setup-tempo/example-demo-app/)
- [Beyond Tracing with Grafana Tempo (video)](https://www.youtube.com/watch?v=zVHHeO8tAWQ)
- [How to Get Started with Tempo (video)](https://www.youtube.com/watch?v=pUAmL28uzos)
- [How to Query Span Events with TraceQL (video)](https://www.youtube.com/watch?v=3_TID7WUcBY)
- [New TraceQL Features, Tempo 2.10 (video)](https://www.youtube.com/watch?v=5aX3NxSVwMw)
- [Tempo GitHub Repository](https://github.com/grafana/tempo)

**Pyroscope**

- [Pyroscope Documentation](https://grafana.com/docs/pyroscope/latest/)
- [Getting Started](https://grafana.com/docs/pyroscope/latest/get-started/)
- [Pyroscope Architecture](https://grafana.com/docs/pyroscope/latest/reference-pyroscope-architecture/)
- [Pyroscope Data Source in Grafana](https://grafana.com/docs/grafana/latest/datasources/pyroscope/)
- [Continuous Profiling with Pyroscope (video)](https://www.youtube.com/watch?v=XL2yTCPy2e0)
- [Pyroscope GitHub Repository](https://github.com/grafana/pyroscope)

</details>
