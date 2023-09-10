Diagnostics Client plugin allows you to monitor your application's counters and metrics. This can be very handy as a first step in investigating a problem. With counters and metrics, you can get a bird's eye view of how your application is performing overall. They can give you a good clue as to what the next steps should be.

<img width="700" alt="counters-and-metrics" src="https://github.com/rafaelldi/diagnostics-client-plugin/assets/16965141/17380cac-8940-4d09-8cc6-455dd6a2f597">

## Counters

One way to monitor the performance of your application is to use [`EventCounters`](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/event-counters). The runtime itself and some libraries provide pre-built counters, but it is also possible to [create your own counter](custom-counters.md). The plugin acts as a [dotnet-counters](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-counters) tool, allowing you to watch counter values or export them to a file.

> [!NOTE]
> `System.Diagnostics.Metrics` API is now
> the [preferred](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/compare-metric-apis) way to add metrics to
> your application. `EventCounters` API will probably not receive any updates or enhancements in the future.