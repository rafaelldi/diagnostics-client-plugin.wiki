Documentation you can find [here](https://rafaelldi.github.io/diagnostics-client-plugin/starter-topic.html).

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