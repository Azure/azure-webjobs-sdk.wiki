## Development Settings

You can use the `JobHostConfiguration.IsDevelopment` property and `JobHostConfiguration.UseDevelopmentSettings` method to conditionally configure certain options to facilitate local development. To configure your machine for local development, set a local environment variable named `AzureWebJobsEnv` with value `Development`. This pattern ensures that you're only using these settings when running/debugging locally - in Azure this environment variable won't be set and you'll be running with the optimal production settings.

Once you've done that, you can modify your startup code as follows:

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
* sets `JobHostConfiguration.Singleton.ListenerLockPeriod` to 15 seconds to aid in rapid iterative development
