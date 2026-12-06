# Question 30: How do you implement observability (logs, metrics, traces) in Node.js microservices with OpenTelemetry?

**Difficulty:** Advanced

---

## Answer

**Monitoring** tells you **whether** something is wrong (known failure modes, dashboards, alerts). **Observability** lets you understand **why** — including problems you didn't anticipate — by asking new questions of your telemetry without shipping new code.

### The three pillars (plus one)

| Signal | Answers | Node.js tooling |
| --- | --- | --- |
| **Logs** | What happened, in detail, for a specific event | pino/winston, structured JSON, correlated with trace IDs |
| **Metrics** | How much/how often/how fast, aggregated over time (cheap to store, great for alerts) | OpenTelemetry metrics, prom-client, StatsD |
| **Traces** | Where time is spent across services for one request; causal relationships | **OpenTelemetry** → Jaeger, Tempo, Zipkin, Honeycomb, Datadog, New Relic |
| **Profiles** (4th) | Which code consumes CPU/memory | Continuous profiling (Pyroscope, Datadog) |

### Distributed tracing concepts

- **Trace:** the full journey of one request through all services.
- **Span:** one unit of work (an HTTP handler, a DB query, an outgoing call) with start/end time, attributes, status, events.
- **Context propagation:** trace ID and parent span ID travel between services in the **W3C `traceparent` header** (and through message headers for queues), so spans link into one tree.
- **Sampling:** keep a fraction of traces to control cost — **head sampling** (decide at the start, e.g., 10%) or **tail sampling** in the Collector (decide after seeing the whole trace, e.g., keep all errors and slow traces).

### OpenTelemetry (OTel)

The **vendor-neutral CNCF standard** for generating and exporting telemetry:

- **API + SDK** for Node.js (`@opentelemetry/sdk-node`).
- **Auto-instrumentation** (`@opentelemetry/auto-instrumentations-node`) patches `http`, `express`, `fastify`, `pg`, `mysql2`, `mongodb`, `ioredis`/`redis`, `kafkajs`, `amqplib`, `undici`/`fetch`, gRPC, and more — creating spans and propagating context automatically.
- **OTLP** protocol to send data to an **OpenTelemetry Collector**, which processes (batching, tail sampling, redaction) and exports to any backend.
- **Semantic conventions:** standard attribute names (`http.request.method`, `db.system`, `server.address`...).

In Node.js, context flows across `await` boundaries via **`AsyncLocalStorage`**, which OTel uses internally.

### What "good" looks like

- Every log line includes `trace_id` and `span_id` → jump from a log to the trace and back.
- **RED metrics** per service/route, **USE** metrics for resources, **event loop delay/ELU**, **business metrics**.
- **SLOs** (e.g., 99.9% of requests < 300 ms) with **burn-rate alerts** instead of noisy threshold alerts.
- Consistent **service.name**, **service.version**, **deployment.environment** resource attributes → compare before/after deploys.
- Low-cardinality metric labels; high-cardinality detail goes into traces/logs.

---

## How it works

```mermaid
sequenceDiagram
    participant C as Client
    participant GW as API Gateway (Node)
    participant OS as Order Service (Node)
    participant DB as PostgreSQL
    participant K as Kafka
    participant NS as Notification Service (Node)
    participant COL as OTel Collector

    C->>GW: POST /orders
    Note over GW: span A (root) trace_id=abc
    GW->>OS: POST /orders  traceparent: 00-abc-A-01
    Note over OS: span B (child of A)
    OS->>DB: INSERT order (span C)
    OS->>K: produce order.placed (span D)<br/>headers: traceparent 00-abc-D-01
    OS-->>GW: 201
    GW-->>C: 201
    K->>NS: consume (span E, child of D)
    NS->>NS: send email (span F)
    GW-->>COL: spans A (OTLP, batched)
    OS-->>COL: spans B, C, D
    NS-->>COL: spans E, F
    COL->>COL: tail sampling, redaction
    COL-->>COL: export to Tempo/Jaeger + metrics to Prometheus + logs to Loki
```

**How to read it:** the same `trace_id` (`abc`) travels through HTTP headers and Kafka message headers. Each service exports its spans asynchronously to the Collector, which assembles a single trace tree spanning the gateway, order service, database, broker, and notification service.

---

## Code Example

### 1. Bootstrap OpenTelemetry before the app loads

```javascript
// instrumentation.js — loaded with: node --import ./instrumentation.js src/server.js
import { NodeSDK } from '@opentelemetry/sdk-node';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http';
import { OTLPMetricExporter } from '@opentelemetry/exporter-metrics-otlp-http';
import { PeriodicExportingMetricReader } from '@opentelemetry/sdk-metrics';
import { resourceFromAttributes } from '@opentelemetry/resources';
import { ATTR_SERVICE_NAME, ATTR_SERVICE_VERSION } from '@opentelemetry/semantic-conventions';
import { ParentBasedSampler, TraceIdRatioBasedSampler } from '@opentelemetry/sdk-trace-base';

const sdk = new NodeSDK({
  resource: resourceFromAttributes({
    [ATTR_SERVICE_NAME]: 'order-service',
    [ATTR_SERVICE_VERSION]: process.env.APP_VERSION ?? 'dev',
    'deployment.environment.name': process.env.APP_ENV ?? 'local',
  }),
  traceExporter: new OTLPTraceExporter(),   // defaults to http://localhost:4318/v1/traces (OTEL_EXPORTER_OTLP_ENDPOINT)
  metricReader: new PeriodicExportingMetricReader({ exporter: new OTLPMetricExporter(), exportIntervalMillis: 15_000 }),
  sampler: new ParentBasedSampler({ root: new TraceIdRatioBasedSampler(0.2) }), // 20% of new traces; follow parent decision
  instrumentations: [
    getNodeAutoInstrumentations({
      '@opentelemetry/instrumentation-fs': { enabled: false },      // too noisy
      '@opentelemetry/instrumentation-http': {
        ignoreIncomingRequestHook: (req) => req.url?.startsWith('/health') ?? false,
      },
    }),
  ],
});

sdk.start();

process.on('SIGTERM', () => {
  sdk.shutdown().finally(() => process.exit(0)); // flush remaining telemetry
});
```

### 2. Custom spans, attributes, and business metrics

```javascript
// place-order.js
import { trace, metrics, SpanStatusCode } from '@opentelemetry/api';

const tracer = trace.getTracer('order-service');
const meter = metrics.getMeter('order-service');
const ordersPlaced = meter.createCounter('orders_placed_total', { description: 'Orders placed' });
const orderValue = meter.createHistogram('order_value_usd', { unit: 'USD' });

export async function placeOrder(input) {
  return tracer.startActiveSpan('placeOrder', async (span) => {
    try {
      span.setAttributes({ 'order.items_count': input.items.length, 'customer.tier': input.customerTier });

      const priced = await tracer.startActiveSpan('calculatePricing', async (child) => {
        try {
          return await pricingService.calculate(input.items); // auto-instrumented HTTP call nested here
        } finally {
          child.end();
        }
      });

      const order = await orderRepository.create({ ...input, totalCents: priced.totalCents }); // pg span auto-created
      span.addEvent('order.persisted', { 'order.id': order.id });

      ordersPlaced.add(1, { 'customer.tier': input.customerTier, 'payment.method': input.paymentMethod });
      orderValue.record(priced.totalCents / 100, { 'customer.tier': input.customerTier });
      return order;
    } catch (error) {
      span.recordException(error);
      span.setStatus({ code: SpanStatusCode.ERROR, message: error.message });
      throw error;
    } finally {
      span.end();
    }
  });
}
```

### 3. Correlate logs with traces

```javascript
// logger.js
import pino from 'pino';
import { trace } from '@opentelemetry/api';

export const logger = pino({
  mixin() {
    const spanContext = trace.getActiveSpan()?.spanContext();
    return spanContext ? { trace_id: spanContext.traceId, span_id: spanContext.spanId } : {};
  },
});
// (@opentelemetry/instrumentation-pino can inject these automatically)
```

### 4. Propagating context through a message queue manually (if not auto-instrumented)

```javascript
import { context, propagation, trace } from '@opentelemetry/api';

// Producer: inject the current context into message headers
const headers = {};
propagation.inject(context.active(), headers);
await channel.publish('domain-events', 'order.placed', Buffer.from(JSON.stringify(event)), { headers });

// Consumer: extract and continue the trace
const parentContext = propagation.extract(context.active(), msg.properties.headers);
await context.with(parentContext, () =>
  trace.getTracer('notification-service').startActiveSpan('handle order.placed', async (span) => {
    try {
      await handleOrderPlaced(event);
    } finally {
      span.end();
    }
  }),
);
```

### 5. Collector with tail sampling (keep errors + slow traces)

```yaml
# otel-collector.yaml
receivers:
  otlp:
    protocols: { http: {}, grpc: {} }
processors:
  batch: {}
  tail_sampling:
    decision_wait: 10s
    policies:
      - { name: errors, type: status_code, status_code: { status_codes: [ERROR] } }
      - { name: slow, type: latency, latency: { threshold_ms: 1000 } }
      - { name: sample-rest, type: probabilistic, probabilistic: { sampling_percentage: 5 } }
exporters:
  otlp/tempo: { endpoint: tempo:4317, tls: { insecure: true } }
  prometheus: { endpoint: 0.0.0.0:9464 }
service:
  pipelines:
    traces: { receivers: [otlp], processors: [tail_sampling, batch], exporters: [otlp/tempo] }
    metrics: { receivers: [otlp], processors: [batch], exporters: [prometheus] }
```

## Code Explanation

- **`--import ./instrumentation.js`** loads OTel **before** application modules so it can patch `http`, `pg`, etc. (ESM requires loading instrumentation first; for CommonJS, `--require`).
- **Resource attributes** identify the service, version, and environment on every span and metric — essential to compare deploys.
- **Sampler:** `ParentBasedSampler` respects the upstream decision (so traces aren't broken across services) and samples 20% of new root traces. The Collector's **tail sampling** then keeps **all** errors and slow traces plus 5% of the rest — great signal at a fraction of the cost.
- **Custom spans** (`startActiveSpan`) wrap business operations; auto-instrumented DB/HTTP spans nest inside them automatically because the active context flows through `AsyncLocalStorage`. Always `end()` spans in `finally`, and record exceptions with error status.
- **Metrics:** counters/histograms with **low-cardinality** attributes (tier, payment method — not user IDs).
- **Log correlation:** the pino `mixin` adds `trace_id`/`span_id` to each log line, enabling "show me logs for this trace".
- **Queue propagation:** `propagation.inject/extract` carries `traceparent` through message headers, linking producer and consumer spans.
- **Graceful shutdown:** `sdk.shutdown()` flushes buffered spans so the last requests before a deploy aren't lost.

---

## Real-World Example

Users reported random slow checkouts (~1 in 50). Metrics showed p99 latency of 4 s but averages were fine, and logs had no errors. A trace of a slow request revealed the checkout service called the tax service, which called a geo-IP service — which performed a **DNS lookup** that occasionally took 3.8 s due to a misconfigured resolver in one availability zone. Without distributed tracing, the team would have been blaming the database. Tail sampling made sure these rare slow traces were always kept.

---

## Interview Tip

- Distinguish **monitoring vs observability** and explain **logs, metrics, traces** (and profiles).
- Explain **spans, context propagation (`traceparent`), sampling (head vs tail)**, and the **Collector**.
- Mention **auto-instrumentation via `--import`**, **AsyncLocalStorage** for context, **log-trace correlation**, **low-cardinality metrics**, and **SLO/burn-rate alerting**.
