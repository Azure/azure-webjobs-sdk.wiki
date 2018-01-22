The .NET Framework contains an API called [ServicePointManager.DefaultConnectionLimit](https://msdn.microsoft.com/en-us/library/system.net.servicepointmanager.defaultconnectionlimit(v=vs.110).aspx) that is used to control the number of concurrent connections to a specific host. This setting can be confusing, but in the context of WebJobs, it is recommended that you increase this value from the default of 2 before starting your WebJobs host.

The exact value that you set this to can vary based on the design of your WebJobs, but even setting the value to `Int32.MaxValue` should work in the majority of cases, and is the default value configured by ASP.NET applications. This value will likely be acceptable for any WebJobs running in a Basic or above App Service Plan, which is required for the Always On setting. 

If your WebJob is running in a Free or Shared App Service Plan, your application will be restricted by the App Service Sandbox which currently has a [connection limit of 300](https://github.com/projectkudu/kudu/wiki/Azure-Web-App-sandbox#per-sandbox-per-appper-site-numerical-limits). With an unbound connection limit, it's more likely thatconnection threshold and the site will be shut down. In that case, setting `DefaultConnectionLimit` to something lower, like 50 or 100, can prevent this from happening and still allow for sufficient throughput.

It is important that this setting is configured before any HTTP requests are made. For this reason, it can be unreliable for the WebJobs host to adjust the setting automatically; there may be HTTP requests that occur before the host starts and this can lead to unexpected behavior. The best approach is to set the value immediately in your `Main` method, before initializing the `JobHost`:

```
static void Main(string[] args)
{
    // Set this immediately so that it is used by all requests.
    ServicePointManager.DefaultConnectionLimit = Int32.MaxValue;

    var host = new JobHost();
    host.RunAndBlock();
}
```