# Semantic Kernel GenAI Telemetry Sample

This minimal API demonstrates how to wrap Semantic Kernel chat completions with
OpenTelemetry GenAI semantic conventions. It wires up `SkOtel` middleware and a
delegating handler so every request emits spans, metrics, and cost counters that
flow to any OTLP-capable backend (Tempo, Grafana Cloud, Application Insights, etc.).

## Prerequisites

- .NET 8 SDK
- Optional: Docker Desktop (if you want to use the bundled Collector + Grafana stack)

## Running the sample

```bash
dotnet run --project dotnet/samples/sk-chat/SkChat.csproj --urls http://localhost:7080
```

Send a chat request:

```bash
curl -s http://localhost:7080/chat \
  -H "Content-Type: application/json" \
  -d '{"question":"How do GenAI semantic conventions work?"}' | jq
```

## Exporting telemetry

The sample looks for the OTLP endpoint in `OTEL_EXPORTER_OTLP_ENDPOINT` (defaults
to `http://localhost:4317`). You can point it at your own collector or run the
repo-wide stack:

```bash
./scripts/run_all.sh
```

This boots:

- OpenTelemetry Collector with OTLP ingest
- Tempo + Prometheus for traces/metrics storage
- Grafana with the pre-built `genai-overview` dashboard
- The Semantic Kernel chat API on `http://localhost:7080`

## What you get

- Spans tagged with `gen_ai.*` attributes for prompts, completions, finish reasons, and caching.
- Metric histograms/counters for operation latency, token usage, tool calls, and RAG latency.
- Cost counters (USD) computed from the configured price-per-token.

See `dotnet/libs/sk-otel/SemanticKernelTelemetry*.cs` for the tagging strategy and
`docs/snippets/semantic-kernel.md` for a cut-down code snippet you can paste into
your own ASP.NET Core apps.
