_Note: Application Insights is supported in package version 2.1.0-beta4 on nuget: [Microsoft.Azure.WebJobs.Logging.ApplicationInsights](https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Logging.ApplicationInsights/2.1.0-beta4)_

WebJobs projects can optionally configure a logger that will log all function results (individual and/or aggregated) and traces to Application Insights.

This new logging pipeline uses the [Microsoft.Extensions.Logging](https://www.nuget.org/packages/Microsoft.Extensions.Logging) packages to allow registration of any number of LoggingProviders. WebJobs has a specific `ApplicationInsightsLoggingProvider` that you can register to enable this new functionality. For more general information on Microsoft.Extensions.Logging, see [Introduction to Logging in ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging). 

The usage of Application Insights in WebJobs differs between WebJobs v2 and WebJobs v3. The individual explanations are:

- [WebJobs Version 2.x](#webjobs-version-2x)
- [WebJobs Version 3.x](#webjobs-version-3x)

# WebJobs Version 2.x

### Getting started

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

### Filtering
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

### Flushing Application Insights Logs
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

### ITelemetryClientFactory
The `TelemetryClient` used internally by WebJobs is created by a class that implements `ITelemetryClientFactory`. By default, this is the `DefaultTelemetryClientFactory`: https://github.com/Azure/azure-webjobs-sdk/blob/dev/src/Microsoft.Azure.WebJobs.Logging.ApplicationInsights/DefaultTelemetryClientFactory.cs.

If you want to modify any part of the Application Insights pipeline, you can supply your own `ITelemetryClientFactory` and the host will use your class to construct a `TelemetryClient`. For example, this code overrides the `DefaultTelemetryClientFactory` to modify a property of the `ServerTelemetryChannel`:

```csharp
private class CustomTelemetryClientFactory : DefaultTelemetryClientFactory
{
    public CustomTelemetryClientFactory(string instrumentationKey, Func<string, LogLevel, bool> filter)
        : base(instrumentationKey, new SamplingPercentageEstimatorSettings(), filter)
    {
    }

    protected override ITelemetryChannel CreateTelemetryChannel()
    {
        ServerTelemetryChannel channel = new ServerTelemetryChannel();

        // change the default from 30 seconds to 15 seconds
        channel.MaxTelemetryBufferDelay = TimeSpan.FromSeconds(15);

        return channel;
    }
}
```

Then you can create and use this factory when registering the `ApplicationInsightsLoggerProvider`:

```csharp
var clientFactory = new CustomTelemetryClientFactory(instrumentationKey, filter.Filter);

config.LoggerFactory = new LoggerFactory()
    .AddApplicationInsights(clientFactory);
```

# WebJobs Version 3.x

### Getting Started

WebJobs v3 uses the [.NET Core Generic Host](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host?view=aspnetcore-2.1) to configure and run the WebJobs application. This means that types like `JobHostConfiguration` no longer exist in WebJovs v3. Instead, configuration is all done via the .NET Core [dependency injection](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection?view=aspnetcore-2.1), [configuration](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/?view=aspnetcore-2.1), and [options](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-2.1) patterns. This topic will focus exclusively on how to register an Application Insights logger with the host. See [Logging in ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging/?view=aspnetcore-2.1) for more details on the .NET Core logging patterns.

The repo also contains a [fully-functional sample project](https://github.com/Azure/azure-webjobs-sdk/blob/dev/sample/SampleHost/Program.cs) with several configuration examples. See the call to `ConfigureLogging()` for an example of how to configure Application Insights.

To get started:
1. Create an Application Insights instance. 
   1. Application type should be set to General
   2. Grab the instrumentation key
2. Add the `Microsoft.Azure.WebJobs.Logging.ApplicationInsights` nuget package to your project
3. Call `ConfigureLogging()` from your `HostBuilder` and add a call to `AddApplicationInsights()` in the callback.

```csharp
var builder = new HostBuilder()
    .UseEnvironment("Development")
      .ConfigureWebJobs(b =>
      {
          // Add extensions and other WebJobs services
      })
      .ConfigureAppConfiguration(b =>
      {
         // Add configuration sources          
      })
      .ConfigureLogging((context, b) =>
      {
          // Add Logging Providers
          b.AddConsole();

          // If this key exists in any config, use it to enable App Insights
          string appInsightsKey = context.Configuration["APPINSIGHTS_INSTRUMENTATIONKEY"];
          if (!string.IsNullOrEmpty(appInsightsKey))
          {
              // This uses the options callback to explicitly set the instrumentation key.
              b.AddApplicationInsights(o => o.InstrumentationKey = appInsightsKey);
          }
      })
      .UseConsoleLifetime();
}
```

When the host starts, you should see logs in the console from the specified Console Logger. You should also start to see data flowing to your Application Insights instance. Note that it can take several minutes for this data to be flushed and processed before it appears. 

The experience that you'll get when using Application Insights with WebJobs is almost identical to the experience with Azure Functions. For more details, see the [Application Insights + Azure Functions experience overview](http://aka.ms/func-ai)

### Filtering

Every trace with an `ILogger` has an associated `Category`. Those categories can be filtered to any one of several [LogLevels](https://docs.microsoft.com/en-us/aspnet/core/api/microsoft.extensions.logging.loglevel). With this category, all logs can be filtered in exactly the same way as logs from any .NET Core application. See [Log filtering in .NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging/?view=aspnetcore-2.1#log-filtering) for more information.

### Flushing Application Insights Logs
No extra action is required in v3 (unlike v2) to flush the TelemetryClient when the host stops. The .NET Core dependency injection system will automatically dispose of the registered `ApplicationInsightsLoggerProvider`, which will flush the `TelemetryClient`.

### Modifying the TelemetryConfiguration and TelemetryClient
Everything registered for the `ApplicationInsightsLoggingProvider` is done using .NET Core dependency injection patterns. There is no `ITelemetryClientFactory` like in WebJobs v2, but by registering your own `TelemetryClient` or `TelemetryConfiguration`, you can control how logging is done in your application. For reference, all of the default registered Application Insights services can be found in [ApplicationInsightsServiceCollectionExtensions.cs](https://github.com/Azure/azure-webjobs-sdk/blob/dev/src/Microsoft.Azure.WebJobs.Logging.ApplicationInsights/Extensions/ApplicationInsightsServiceCollectionExtensions.cs).

This example shows how to add your own custom `ITelemetryInitializer` to the default `TelemetryConfiguration`.

First, create an initializer:

```csharp
internal class MyTelemetryInitializer : ITelemetryInitializer
{
    public void Initialize(ITelemetry telemetry)
    {
        // Do something with telemetry
    }
}
```

Working from the `HostBuilder` example above, add a call to `ConfigureServices()` and register your custom initializer. When the `TelemetryConfiguration` is constructed, all registered types of `ITelemetryInitializer` are included.

```csharp
var builder = new HostBuilder()
    .UseEnvironment("Development")
      .ConfigureWebJobs(b =>
      {
          // Add extensions and other WebJobs services
      })
      .ConfigureAppConfiguration(b =>
      {
         // Add configuration sources          
      })
      .ConfigureLogging((context, b) =>
      {
          // Add Logging Providers
          b.AddConsole();

          // If this key exists in any config, use it to enable App Insights
          string appInsightsKey = context.Configuration["APPINSIGHTS_INSTRUMENTATIONKEY"];
          if (!string.IsNullOrEmpty(appInsightsKey))
          {
              // This uses the options callback to explicitly set the instrumentation key.
              b.AddApplicationInsights(o => o.InstrumentationKey = appInsightsKey);
          }
      })
      .ConfigureServices(services =>
      {
          // Register your initializer
          services.AddSingleton<ITelemetryInitializer, MyTelemetryInitializer>();
      })
      .UseConsoleLifetime();
}
```