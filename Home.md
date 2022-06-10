Welcome to the diagnostics-client-plugin wiki!

# Counters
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
* [Metrics](https://docs.microsoft.com/en-us/dotnet/core/diagnostics/metrics)
* [EventCounters and Metrics](https://rafaelldi.blog/posts/counters-and-metrics/)

# Traces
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