Welcome to the diagnostics-client-plugin wiki!

# Counters
_Provider list format_: a comma-separated list of counter providers. Each provider contains of its name and, optionally, list of metrics `provider-name[metric1,metric2]`. If the list of metrics is not specified, all metrics from that provider will be shown.

_Default value_: `System.Runtime`.

_Examples_:
* `System.Runtime`
* `System.Runtime[cpu-usage,alloc-rate,exception-count]`
* `System.Runtime,Microsoft.AspNetCore.Hosting`
* `System.Runtime[cpu-usage,alloc-rate,exception-count],Microsoft.AspNetCore.Hosting[total-requests,requests-per-second]`

_Additional_:
* [Well-known EventCounters in .NET](https://docs.microsoft.com/en-us/dotnet/core/diagnostics/available-counters)