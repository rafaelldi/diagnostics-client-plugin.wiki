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

# Traces