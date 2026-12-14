---
layout: post
title: "Counting spans: a recording OTLP collector"
---

In the [logz post]({% post_url 2026-11-02-logz %}) I said OpenTelemetry is not
what I reach for when the question is "does this line even run". This
post is about the opposite case: the app already has tracing, and the
question is whether the traces are telling the truth.

## The span that never arrives

In .NET, a span is a `System.Diagnostics.Activity`. The OpenTelemetry
SDK hooks `ActivityStopped`, and that is the only point where a span is
handed to the exporter. An activity that is started and never stopped
is never exported. There is no error and no warning. The backend shows
a trace with one less child than the code created, and nothing on the
screen says so.

This is easy to get wrong. `using var` is fine, but an activity kept in
a field, passed across an `await`, or started on one path and stopped
on another, can leak:

```csharp
for (var i = 1; i <= 3; i++)
{
    using var order = source.StartActivity("place-order");
    using (source.StartActivity("charge-card")) { await Task.Delay(10); }

    var reserve = source.StartActivity("reserve-stock");
    await Task.Delay(10);
    if (i != 2) reserve?.Stop();   // bug: order 2 never stops it
}
```

Nine activities start. Open the trace for order 2 in a dashboard and it
looks fine: `place-order` with a `charge-card` child. Whether there
should have been a third child is something the dashboard cannot know.

Asserting inside the process does not help much either. A test can
count `ActivityStarted` and `ActivityStopped` events, but that checks
the `ActivitySource`, not what went over the wire. Sampling, filters,
processors and the exporter all sit between the two.

## Record what was exported

What I wanted was a file with every export in it, so I could count. The
collector I use for this is a small ASP.NET Core app. It listens where
an exporter expects a collector, on 4317 for gRPC and 4318 for HTTP,
and for every export it:

* appends one JSON object to `logs/otlp.jsonl`,
* prints a one line summary,
* forwards gRPC exports to a real backend on 5317, in my case the
  [Aspire dashboard](https://aspire.dev/dashboard/overview/).

The app under test needs no change other than the endpoint, so the
dashboard still shows everything, and the file is there when I want
to check it.

Running the loop above against it:

```
$ dotnet run
started 9 activities
```

```
18:49:45.639 traces  grpc             8 spans from ipv6:[::1]:60601
```

Nine started, eight received. Now the question is which one:

```sh
jq -r 'select(.signal=="traces")
  | .payload.resourceSpans[].scopeSpans[].spans[]
  | "\(.traceId[0:8]) \(.spanId) \(.parentSpanId // "-") \(.name)"' \
  logs/otlp.jsonl
```

```
5b390de6 c6cc9a4e96bf5c31 d1a70724db2f08ae charge-card
5b390de6 78806fbe0d34aa78 d1a70724db2f08ae reserve-stock
5b390de6 d1a70724db2f08ae - place-order
5c46ae74 0b4900adf146cb61 6d614aa8c155da8c charge-card
5c46ae74 6d614aa8c155da8c - place-order
87ecd3d1 b84673388872690f 2457f82a8e12b777 charge-card
87ecd3d1 4f820b8a7ceba3df 2457f82a8e12b777 reserve-stock
87ecd3d1 2457f82a8e12b777 - place-order
```

Trace `5c46ae74` has no `reserve-stock`. In a real app I compare the
recording against whatever the app or a test harness says it started,
grouped by span name, and the leak shows up as a count that does not
match.

## Details that mattered

A few things were not obvious when I wrote it.

Ids are rewritten to hex. The gRPC payload is protobuf, and protobuf's
JSON formatter writes `bytes` fields as base64. Every backend UI and
every `traceparent` header shows ids as hex, so the collector rewrites
`traceId`, `spanId` and `parentSpanId` before writing the line. That
means I can take an id from a dashboard, a log line or a captured
request and `grep` for it directly.

OTLP/JSON bodies on the HTTP port are kept as they arrived. OTLP/JSON
already uses hex ids, and parsing it with the protobuf JSON parser would
read them as base64 and corrupt them.

A failed forward is still acknowledged. If nothing is listening on 5317
the collector notes the failure and returns success to the exporter.
The export is already on disk, and a retrying exporter would only add
noise to the recording. That is the second line in the run above:

```
18:49:49.813 forwarding traces to http://localhost:5317 failed: Unavailable Error connecting to subchannel.
```

Only gRPC is forwarded. HTTP exports are recorded and not passed on.
That keeps the forwarding code to one client, and all my .NET apps use
gRPC anyway.

The forward has a 10 second deadline. A backend that accepts the
connection and then never answers would otherwise hold up the exporter
waiting on the collector.

## Setup

The collector owns the standard ports, so the dashboard's OTLP port is
published on 5317 instead:

```sh
docker run --rm -d --name aspire-dashboard \
  -p 18888:18888 -p 5317:18889 \
  -e DOTNET_DASHBOARD_UNSECURED_ALLOW_ANONYMOUS=true \
  mcr.microsoft.com/dotnet/aspire-dashboard:latest
```

The collector itself is one `Program.cs` plus the OTLP `.proto` files
from [opentelemetry-proto](https://github.com/open-telemetry/opentelemetry-proto),
compiled with `Grpc.AspNetCore` for both server and client stubs. The
gRPC handler for traces is the whole idea in four lines:

```csharp
public override Task<ExportTraceServiceResponse> Export(
    ExportTraceServiceRequest request, ServerCallContext context)
{
    Sink.Append("traces", "grpc", context.Peer, Sink.ToJson(request));
    return Forwarder.SendAsync(request, context.CancellationToken);
}
```

The OpenTelemetry Collector can do the same with its file exporter and
a pipeline that fans out to two exporters. I wanted something I could
read end to end in a few minutes and change without learning its config
format, and for a development machine that was enough.

I wrote this post with Claude Code, Anthropic's AI coding tool, using the
Claude Opus 5.5 model.
