_Note: Application Insights is supported in package version 2.1.0-beta4 on nuget: [Microsoft.Azure.WebJobs.Logging.ApplicationInsights](https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Logging.ApplicationInsights/2.1.0-beta4)_

WebJobs projects can optionally configure a logger that will log all function results (individual and/or aggregated) and traces to Application Insights.

This new logging pipeline uses the [Microsoft.Extensions.Logging](https://www.nuget.org/packages/Microsoft.Extensions.Logging) packages to allow registration of any number of LoggingProviders. WebJobs has a specific `ApplicationInsightsLoggingProvider` that you can register to enable this new functionality. For more general information on Microsoft.Extensnsions.Logging, see [Introduction to Logging in ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging). 

# Getting started

To get started:
1. Create an Application Insights instance. 
   1. Application type should be set to General
   2. Grab the instrumentation key
2. Add the `Microsoft.Azure.WebJobs.Logging.ApplicationInsights` nuget package to your project
3. Add the `Microsoft.Extensions.Logging` nuget package to your project. This package includes the concrete implementation of the `ILoggerFactory` interface.
3. On the `JobHostConfiguration`, create a new `LoggerFactory` and register Application Insights as well as any other loggers. The below example also registers the default Console Logger, which allows us to turn of console logging via the WebJobs `TraceWriter`. Note that the Console Logger is available from the `Microsoft.Extensions.Logging.Console` nuget package.

```csharp
var config = new JobHostConfiguration();

// If this variable exists, build up a LoggerFactory with ApplicationInsights and a Console Logger
string instrumentationKey = Environment.GetEnvironmentVariable("APPINSIGHTS_INSTRUMENTATIONKEY");
if (!string.IsNullOrEmpty(instrumentationKey))
{
    // Wire up with default filters; Filtering will be explained later.
    config.LoggerFactory = new LoggerFactory()
        .AddApplicationInsights(instrumentationKey, null)
        .AddConsole();

    config.Tracing.ConsoleLevel = TraceLevel.Off;
}
```

When the host starts, you should see logs in the console from the specified Console Logger. You should also start to see data flowing to your Application Insights instance. Note that it can take several minutes for this data to be flushed and processed before it appears. 

The experience that you'll get when using Application Insights with WebJobs is almost identical to the experience with Azure Functions. For more details, see the [Application Insights + Azure Functions experience overview](http://aka.ms/func-ai) 

# Filtering
Every trace with an `ILogger` has an associated `Category`. Those categories can be filtered to any one of several [LogLevels](https://docs.microsoft.com/en-us/aspnet/core/api/microsoft.extensions.logging.loglevel). To make it easier to create a filter, WebJobs provides the `LogCategoryFilter` that can be passed into many of the existing `LoggerProviders` (including Application Insights and Console).

The `LogCategoryFilter` has a `Default` property with an initial value of `Information`, meaning that any messages with levels of `Information`, `Warning`, `Error` or `Critical` will be logged, but any messages with levels of `Debug` or `Trace` will be filtered away.

The `CategoryLevels` property allows you to specify log levels for specific categories so you can fine-tune the logging output. If no match is found within the `CategoryLevels` dictionary, the filter will fall back to the `Default` value when deciding whether to filter the message.

The following example constructs a filter that by default filters all logs at the `Warning` level, but any categories of `Function` or `Host.Results` will be filtered at the `Error` level. The `LogCategoryFilter` will compare the current category to all registered `CategoryLevels` and choose the longest match. This means that the `Debug` level registered for `Host.Triggers` will match `Host.Triggers.Queue` or `Host.Triggers.Blob`. This allows you to control broader categories without needing to add each one.

```csharp
var filter = new LogCategoryFilter();
filter.DefaultLevel = LogLevel.Warning;
filter.CategoryLevels[LogCategories.Function] = LogLevel.Error;
filter.CategoryLevels[LogCategories.Results] = LogLevel.Error;
filter.CategoryLevels["Host.Triggers"] = LogLevel.Debug;

config.LoggerFactory = new LoggerFactory()
    .AddApplicationInsights(instrumentationKey, filter.Filter)
    .AddConsole(filter.Filter);
```

# Flushing Application Insights Logs
Application Insights telemetry is flushed periodically. Make sure to dispose of your created `LoggerFactory` after the host exits, which will explicitly flush the `TelemetryClient`.

```csharp
using (var loggerFactory = new LoggerFactory())
{
    // configure LoggerFactory

    var config = new JobHostConfiguration();
    config.LoggerFactory = loggerFactory;

    var host = new JobHost(config);
    host.RunAndBlock();
}
```

Internally, the `TelemetryClient` created by WebJobs uses the `ServerTelemetryChannel`, which handles scenarios where the Application Insights endpoint is unavailable or throttling incoming requests. For more information, see: http://apmtips.com/blog/2015/09/03/more-telemetry-channels
