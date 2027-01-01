# Signals

## Overview

This part covers the main signals - logs, metrics, traces, and profiles: what each one is, what it's good for, and how they relate to each other. It also covers how trace context travels between services, and how sampling keeps the volume of telemetry manageable.

## Goals

- Understand the difference between traces, logs and metrics.
- Understand the usage for each type of signal, especially the difference between traces and logs.
- Understand what baggage is and how you can use it.
- Understand how you can utilize context to your advantage, and how that context propagates across service boundaries.
- Understand how spans can relate to each other beyond parent-child, using span links.
- Understand what sampling is and why it's needed.
- Understand metric types, cardinality, and RED metrics.
- Understand what profiling adds to the other signals.

## Outcome

The outcome of this part should be a presentation explaining in-depth the concepts of logs, traces, metrics and Profiling and their role when making your system Observable.

In your presentation make sure there is an answer to the following questions:

1. What are signals?
2. What is a trace? What is a span, and what does it consist of?
    - Read about the span context. What does it consist of? Why does it contain those specific fields?
    - Read about span events. What were they designed to record, and how do they differ from regular logs?
    - Read about span links. A span normally has a single parent, but some work doesn't fit that model. Think of a consumer that reads a batch of 50 messages, each produced by a different trace, or a scheduled job kicked off by a request that has long since finished. How do span links describe these relationships, and how is a link different from a parent? Why can't you just make each of the 50 producers the parent?
3. What is context propagation? When a request crosses from one service to the next over the network, how does the receiving service know which trace and span it belongs to?
    - What is baggage? How is it different from the trace context, and what would be a good (and a bad) thing to put in it?
4. How are traces stored in most Observability backends?
5. A busy service can handle thousands of requests per second, each one producing a trace. What is sampling, and what problem does it solve? What's the difference between head-based and tail-based sampling, and what does each trade off?
6. What is a log? What does it consist of?
7. How are logs usually stored? (especially in our unit)
8. Many say logs and traces are very similar. How do they differ and what do they have in common? When will we use each of them?
9. What is log correlation?
    - Metrics can be correlated with traces too. What are exemplars, and what do they let you do?
10. What is a metric? What does it consist of?
11. How are metrics usually stored (especially in our unit)?
12. What is cardinality?
13. What are the different types of metrics? Explain each type and give examples of usages for each type.
14. What are RED metrics?
15. What is profiling? Explain the concept behind it.
16. What issue does profiling come to solve that the other signals don't?
17. What is continuous profiling? Explain the concept behind it.

### Links

Here are some useful links to start from, yet again, you are encouraged to search more and update this list of links if you think they are good:

- <https://opentelemetry.io/docs/concepts/signals>
- <https://opentelemetry.io/docs/concepts/context-propagation/>
- <https://opentelemetry.io/docs/concepts/sampling/>
- [Span Links](https://opentelemetry.io/docs/concepts/signals/traces/#span-links)
- [The RED Method](https://grafana.com/blog/2018/08/02/the-red-method-how-to-instrument-your-services/)
- <https://www.w3.org/TR/baggage/>
- <https://sematext.com/glossary/three-pillars-of-observability/>
- <https://www.oreilly.com/library/view/distributed-systems-observability/9781492033431/ch04.html>
- [Chapter 4](../assets/Distributed-Systems-Observability-eBook.pdf)
- <https://iamondemand.com/blog/the-3-pillars-of-system-observability-logs-metrics-and-tracing/>
- <https://www.splunk.com/en_us/blog/learn/melt-metrics-events-logs-traces.html>
- <https://grafana.com/docs/tempo/latest/set-up-for-tracing/instrument-send/best-practices/>
- <https://codersociety.com/blog/articles/metrics-tracing-logging>
- <https://logz.io/blog/logs-or-metrics/>
- <https://opentelemetry.io/blog/2024/profiling/>
- [Chapter 3](../assets/learning-opentelemetry-setting-up-and-operating-a-modern-observability-system.pdf).
- [Chapter 5](../assets/observability-engineering-achieving-production.pdf)
- [Chapter 6](../assets/observability-engineering-achieving-production.pdf)
- [Chapter 16](../assets/observability-engineering-achieving-production.pdf)
- [Chapter 17](../assets/observability-engineering-achieving-production.pdf)
