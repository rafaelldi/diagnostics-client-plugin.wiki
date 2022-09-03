Welcome to the diagnostics-client-plugin wiki!

# Counters
## Event Counters
_Provider list format_: a comma-separated list of counter providers. Each provider contains of its name and, optionally, list of metrics `provider-name[metric1,metric2]`. If the list of metrics is not specified, all metrics from that provider will be shown.

_Default value_: `System.Runtime`.

_Examples_:
* `System.Runtime`
* `System.Runtime[cpu-usage,working-set]`
* `System.Net.Http[http11-connections-current-total,http20-connections-current-total]`
* `System.Runtime[cpu-usage,working-set],Microsoft.AspNetCore.Hosting`
* `System.Runtime[cpu-usage,working-set],Microsoft.AspNetCore.Hosting[total-requests]`

_Additional_:
* [Well-known EventCounters in .NET](https://docs.microsoft.com/en-us/dotnet/core/diagnostics/available-counters)
* [EventCounters](https://docs.microsoft.com/en-us/dotnet/core/diagnostics/event-counters)
* [EventCounters and Metrics](https://rafaelldi.blog/posts/counters-and-metrics/)

## Metrics
_List of metrics format_: a comma-separated list of meters. Each meter contains of its name and, optionally, list of metrics `meter-name[metric1,metric2]`. If the list of metrics is not specified, all metrics from that meter will be shown.

_Examples_:
* `OpenTelemetry.Instrumentation.Runtime`
* `OpenTelemetry.Instrumentation.Runtime[process.cpu.count]`
* `OpenTelemetry.Instrumentation.Runtime[process.cpu.count,process.runtime.dotnet.gen_0-gc.count]`
* `OpenTelemetry.Instrumentation.Runtime[process.cpu.count],OpenTelemetry.Instrumentation.AspNetCore`
* `OpenTelemetry.Instrumentation.Runtime[process.cpu.count],OpenTelemetry.Instrumentation.AspNetCore[http.server.duration]`

_Additional_:
* [Metrics](https://docs.microsoft.com/en-us/dotnet/core/diagnostics/metrics)
* [OpenTelemetry.Instrumentation.Runtime](https://github.com/open-telemetry/opentelemetry-dotnet-contrib/tree/main/src/OpenTelemetry.Instrumentation.Runtime)
* [OpenTelemetry.Instrumentation.AspNetCore](https://github.com/open-telemetry/opentelemetry-dotnet/tree/main/src/OpenTelemetry.Instrumentation.AspNetCore)
* [OpenTelemetry.Instrumentation.Http](https://github.com/open-telemetry/opentelemetry-dotnet/tree/main/src/OpenTelemetry.Instrumentation.Http)
* [OpenTelemetry .NET](https://github.com/open-telemetry/opentelemetry-dotnet)
* [OpenTelemetry .NET Contrib](https://github.com/open-telemetry/opentelemetry-dotnet-contrib)
* [MetricsEventSource](https://github.com/dotnet/runtime/blob/main/src/libraries/System.Diagnostics.DiagnosticSource/src/System/Diagnostics/Metrics/MetricsEventSource.cs)

# Traces
## Providers
_Provider list format_: a comma-separated list of `EventPipe` providers. Each provider in the format: `provider-name[:[flags][:[level][:[arguments]]]]`. And `arguments` in the format: `key1=value1;key2=value2`.

_Examples_:
* Custom `EvenSource`: `MyEventSource`
* Custom `EvenSource` with flag and level: `MyEventSource:0x1:5`
* .NET runtime exception events: `Microsoft-Windows-DotNETRuntime:0x8000:4`
* Custom `DiagnosticSource`: `Microsoft-Diagnostics-DiagnosticSource:0x2:5`
* Custom `DiagnosticSource` with filtering: `Microsoft-Diagnostics-DiagnosticSource:0x2:5:FilterAndPayloadSpecs=MyDiagnosticSource/MyEvent:-Message`
* Multiple providers: `MyEventSource:0x1:5,Microsoft-Diagnostics-DiagnosticSource:0x2:5:FilterAndPayloadSpecs=MyDiagnosticSource/MyEvent:-Message,Microsoft-Windows-DotNETRuntime:0x8000:4`

_Additional_:
* [Well-known event providers in .NET](https://docs.microsoft.com/en-us/dotnet/core/diagnostics/well-known-event-providers)
* [.NET runtime events](https://docs.microsoft.com/en-us/dotnet/fundamentals/diagnostics/runtime-events)
* [CLR ETW Events](https://docs.microsoft.com/en-us/dotnet/framework/performance/clr-etw-events)
* [EventSource](https://docs.microsoft.com/en-us/dotnet/core/diagnostics/eventsource)
* [Traces and Logs](https://rafaelldi.blog/posts/logs-and-traces/)

## Profiles
* `cpu-sampling` - CPU usage and general .NET runtime information. `Microsoft-DotNETCore-SampleProfiler:0xF00000000000:EventLevel.Informational`, `Microsoft-Windows-DotNETRuntime:Keywords.Default:EventLevel.Informational`.
* `gc-verbose` - GC collections and object allocation sampling. `Microsoft-Windows-DotNETRuntime:Keywords.GC|Keywords.GCHandle|Keywords.Exception:EventLevel.Verbose`.
* `gc-collect` - GC collection at low overhead. `Microsoft-Windows-DotNETRuntime:Keywords.GC:EventLevel.Informational`.