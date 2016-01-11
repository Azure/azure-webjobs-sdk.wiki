# Overview

# Development Settings

You can use the `JobHostConfiguration.IsDevelopment` property and `JobHostConfiguration.UseDevelopmentSettings` method to conditionally configure certain options to facilitate local development. To configure your machine for local development, set a local environment variable named `AzureWebJobsEnv` with value `Development`. Once you've done that, you can modify your startup code as follows:

```csharp
var config = new JobHostConfiguration();

if (config.IsDevelopment)
{
    config.UseDevelopmentSettings();
}

JobHost host = new JobHost(config);
host.RunAndBlock();
```

Some of the settings `JobHostConfiguration.UseDevelopmentSettings` configures include:

* sets `JobHostConfiguration.Tracing.ConsoleLevel` to `TraceLevel.Verbose` to maximize logging output
* sets `JobHostConfiguration.Queues.MaxPollingInterval` to a low value to ensure queue methods are triggered immediately
