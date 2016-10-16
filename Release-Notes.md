Below is a summary of the the main features/bug fixes in the most recent releases. These release notes include changes made to the related Extensions packages of the [azure-webjobs-sdk-extensions](https://github.com/Azure/azure-webjobs-sdk-extensions) repo.

## v2.0.0-beta1

* Move to **latest Azure Storage SDK** version 7.1.2
* In general, moving to latest versions across all dependencies
* **Storage Emulator support**. We've removed the checks that previously disabled this. 
* Simplified programming model for WebJobs SDK Extension authors (see details [here](https://github.com/Azure/azure-webjobs-sdk-extensions/wiki/Rule-based-Binding-Providers))
* New strategy for BlobTrigger polling that decreases trigger delays
* LOTs of **new trigger/binding extensions**. Many of these are in the [azure-webjobs-sdk-extensions](https://github.com/Azure/azure-webjobs-sdk-extensions) repo. See that repo for more details. The new extensions include:
  * **EventHubs** trigger/binder (see [documentation](https://github.com/Azure/azure-webjobs-sdk/wiki/EventHub-support))
  * **ApiHubFile** trigger/binder
  * **ApiHubTable** binder
  * **DocumentDB** binder
  * **NotificationHubs** binder
  * **MobileApps** binder
* Minor breaking changes to the **SendGrid binding**. To bind to a `SendGridMessage` you must now use an `out` parameter, e.g. `out SendGridMessage`. The `ref` keyword is also not supported anymore. To conditionally send a message, or to send multiple messages, bind to `IAsyncCollector<SendGridMessage>` or `ICollector<SendGridMessage>`.
* Expand `IBinder` scenarios by adding a new `Binder` type which can also be bound to. `Binder` provides additional APIs and functionality over `IBinder`
* Make`StorageAccountAttribute`/`ServiceBusAccountAttribute` more flexible by supporting connection setting names that aren't prefixed with "AzureWebJobs" (which was the previous requirement)
* Support for `rand-guid` binding parameter. E.g. you can now use the binding parameter in binding expressions like `[Blob("output/{rand-guid}")]`. The parameter will be automatically resolved to a new guid value.
* Allow `JobHost.Call` argument dictionary to include binding data, in addition to parameter values
* TimerTrigger Updates
  * Moved schedule tracking from file storage to blob storage to deal with slot swap issues
  * Adding `INameResolver` support to TimerTrigger. E.g. `[TimerTrigger("%MySchedule%")]`, where %MySchedule% will be auto resolved if there is a corresponding app setting by that name containing the schedule value.
* Lots of bug fixes

## v1.1.2

* This release was a hotfix release. The only change in this release was to remove the Azure Storage SDK version cap we had in place. See [this issue](https://github.com/Azure/azure-webjobs-sdk/issues/700) for more details on that.

## v1.1.1

* Added support for **cross function** singleton locking via `SingletonScope.Host`. See the [Singleton](https://github.com/Azure/azure-webjobs-sdk/wiki/Singleton) wiki page for more information.
* Added a `JobHostConfiguration.IsDevelopment` flag and a corresponding `JobHostConfiguration.UseDevelopmentSettings()` method to facilitate local development. See the [Running Locally](https://github.com/Azure/azure-webjobs-sdk/wiki/Running-Locally) wiki page for details.
* Added **TraceLevelAttribute** to allow job functions to declare the level of Console/Dashboard logging to perform for that function. By setting the level to `TraceLevel.Off` a function can opt **out of Dashboard logging** (since this logging introduces a bit of overhead) to increase throughput. If the TraceLevel is set to `TraceLevel.Error` for a function, successful invocations will not produce logs, but if a function errors it will produce logs (both Console and Dashboard).
* For **ServiceBus**, added a new virtual method **MessagingProvider.CreateMessageReceiver** to allow users to further customize MessageReceivers as needed. For example, you can now configure advanced options like **PrefetchCount**, etc.
* Added **ServiceBusConfiguration.PrefetchCount** as a top level configuration setting.
* Added **byte[] bindings** for BlobAttribute and BlobTriggerAttribute. You can now bind blobs to a byte[] for both input and output.
* Making our Azure Storage SDK package version requirement explicit to prevent accidental upgrade issues (since the SDK currently only works with version 5.0.2 and below. The package dependency is now set to **[4.3.0, 5.0.2]**.
* Fixed several customer reported bugs

## v1.1.0
See below for all the features in 1.1.0. Check out the [WebJobs SDK Extensions repo](https://github.com/Azure/azure-webjobs-sdk-extensions/wiki) for new triggers such as Files, Timers, SendGrid, WebHooks and more. 

## v1.1.0-rc1

* Added **TimeoutAttribute** allowing functions to declaratively request function cancellation when a timeout expires. This builds on our existing `CancellationToken` binding support.
  * The attribute can be applied at the class/method level. A global timeout can also be specified via `JobHostConfiguration.FunctionTimeout`.
  * To receive the timeout cancellation, a function must include a `CancellationToken` parameter
  * The function should pass the token along to any sub Tasks that are initiated. If the function is not async, it can poll the token for cancellation (`CancellationToken.IsCancellationRequested`), or use the other CancellationToken monitoring methods.
  * [sample here](http://github.com/Azure/azure-webjobs-sdk-samples/blob/master/BasicSamples/MiscOperations/Functions.cs#L125)
* Added **DisableAttribute** allowing for contitional enable/disable of triggered functions (see [sample here](http://github.com/Azure/azure-webjobs-sdk-samples/blob/master/BasicSamples/MiscOperations/Functions.cs#L108)).
  * e.g. you can dynamically enable/disable functions based on application settings
* Added a **CloudBlobDirectory** binding for blobs
* Updates to Singleton 
  * allow specification of storage account (via SingletonAttribute.Account) supporting global level locks
  * added **SingletonMode** allowing for Listener level singletons
* Change JobHost to start all triggered function listeners **in parallel**
* **WebHook Trigger Updates**
  * allow WebHook functions to return custom responses (via **WebHookContext** binding)
  * added [ASP.NET WebHooks SDK](http://blogs.msdn.com/b/webdev/archive/2015/09/04/introducing-microsoft-asp-net-webhooks-preview.aspx) integration
* **ErrorTrigger**
  * allow job functions to be triggered based on error rates (e.g. sliding window, custom, etc.)
  * integrate with 3rd party services to send Email/SMS alerts
  * see [Error Alerting](http://github.com/Azure/azure-webjobs-sdk-extensions/wiki/Error-Alerting) for more information
* **TimerTrigger Updates**
  * added TimerTriggerAttribute.**RunOnStartup** to allow a function to be run immediately on startup (then on schedule thereafter)
* Lots of bug fixes

## v1.1.0-beta1

* **IEnumerable binding for Blobs**
  * You can now bind to a **collection** of blobs (e.g. IEnumerable<CloudBlockBlob>, IEnumerable<string>, CloudBlobContainer, etc.)
  * See [the tests here](http://github.com/Azure/azure-webjobs-sdk/blob/master/test/Microsoft.Azure.WebJobs.Host.EndToEndTests/BlobBindingEndToEndTests.cs#L155) for some examples.
* **Multiple Storage Account support**
  * You can now use multiple storage accounts in your job functions. The account to use can be specified at the Parameter/Function/Class level using the new **StorageAccount** attribute.
  * See sample [here](https://github.com/Azure/azure-webjobs-sdk-samples/blob/master/BasicSamples/MiscOperations/Functions.cs).
  * Addresses issue [#395](http://github.com/Azure/azure-webjobs-sdk/issues/395).
* **Dashboard Multiple Storage Account support**
  * The Dashboard can now correctly display Blob links to blobs in different storage accounts.
  * Addresses issue [#294](http://github.com/Azure/azure-webjobs-sdk/issues/294).
* **ServiceBus Multiple Storage Account support**
  * Similar to the StorageAccountAttribute discussed above, there is a **ServiceBusAccountAttribute** that allows you to specify the ServiceBus account to use in the same way.
  * See sample [here](https://github.com/Azure/azure-webjobs-sdk-samples/blob/master/BasicSamples/MiscOperations/Functions.cs)
* **Added JobHostConfiguration.StorageClientFactory**
  * Allows you to control/customize the Azure Storage SDK clients used by the WebJobs SDK. You can use this to specify/set advanced options on CloudQueueClient/CloudBlobClient/CloudTableClient, etc.
  * Addresses issue [#497](http://github.com/Azure/azure-webjobs-sdk/issues/497).
* **WebHook Trigger**
  * A new trigger extension for triggering functions based on WebHook HTTP requests.
  * See the [WebHooks Walkthrough](http://github.com/Azure/azure-webjobs-sdk-extensions/wiki/WebHooks-Walkthrough) for more information.
* **SendGrid Binder**
  * A new binder extension allowing your functions to easily send emails using [SendGrid](https://sendgrid.com).
  * See the [azure-webjobs-sdk-extensions ReadMe](http://github.com/Azure/azure-webjobs-sdk-extensions/blob/master/README.md) for more information.
* Updates to all Nuget dependencies used by the SDK (moved to latest versions of all dependencies within the current major version).

## v1.1.0-alpha2 (See [Azure Blog post](http://azure.microsoft.com/en-us/blog/updates-to-extensibility-model-of-webbobs-sdk-2/))

* **Singleton**
  * New **SingletonAttribute** for job functions that allows you to declaratively specify that only a single instance of the function should be run at any given time (even across scaled out instances).
  * Behind the scenes, this distributed locking is achieved by using Blob leases.
  * Singleton locking can be based on a custom scopes, which can come from path binding (i.e. from trigger data)
  * Support for **Singleton Listeners** (i.e. a trigger binding can declare its listener Singleton). An example of this is [TimerTrigger](http://github.com/Azure/azure-webjobs-sdk-extensions/blob/master/src/WebJobs.Extensions/Extensions/Timers/Listener/TimerListener.cs#L14). For a timer, you don't want it running the same schedule on multiple scaled out instances.
  * [Sample here](http://github.com/Azure/azure-webjobs-sdk-samples/blob/master/BasicSamples/MiscOperations/Functions.cs#L84)
* **Logging/Tracing Extensibility**
  * Allow custom **TraceWriters** to be plugged into the host via JobHostConfiguration.Tracing
  * Allow the Console output TraceLevel to be customized via `JobHostConfiguration.Tracing.ConsoleLevel`. This is very useful (and recommended) for local debugging.
  * Added a new **TraceWriter binding** (similar to TextWriter) that allows functions to bind to the TraceWriter
  * [Sample here](http://github.com/Azure/azure-webjobs-sdk-samples/blob/master/BasicSamples/MiscOperations/Program.cs#L54)
* **ServiceBus Messaging improvements**
  * Allow deep customization of Message processing via ServiceBusConfiguration.**MessagingProvider**
  * MessagingProvider supports customization of the ServiceBus MessagingFactory and NamespaceManager
  * A new **MessageProcessor** strategy pattern allows you to specify a processor per queue/topic
  * Support message processing **concurrency** by default (previously there was no concurrency)
  * Easy customization of **OnMessageOptions** via ServiceBusConfiguration.MessageOptions
  * [Sample here](http://github.com/Azure/azure-webjobs-sdk-samples/blob/master/BasicSamples/MiscOperations/Program.cs#L70)
* Lowered the JobHostQueuesConfiguration.**MaxPollingInterval** to 100ms (from 2 seconds)
* Fixed bugs in Blob container scan logic
* Misc. bug fixes

## v1.1.0-alpha1 (See [Azure blog post](http://azure.microsoft.com/blog/2015/07/16/extensible-triggers-and-binders-with-azure-webjobs-sdk-1-1-0-alpha1/))

* Open Sourced the WebJobs SDK
* **Extensibility Model for Triggers / Binders**
  * Allows custom triggers/binders to be authored by 3rd parties (for examples see the [azure-webjobs-sdk-extensions repo](http://github.com/Azure/azure-webjobs-sdk-extensions))
* New **TimerTrigger** binding for scheduled jobs
* New **FileTrigger** binding for triggering based on file system events (includes File binding)
* Support for custom Table binding extensions
* Queue Processing improvements
  * Allow custom **QueueProcessors** to be defined per queue to customize message processing
  * Added JobHostQueuesConfiguration.**NewBatchThreshold** to allow for more control over concurrency
  * [Sample here](http://github.com/Azure/azure-webjobs-sdk-samples/blob/master/BasicSamples/MiscOperations/Program.cs#L47)
* Allow **AccessRights** to be specified on ServiceBusTriggerAttribute/ServiceBusAttribute (for scenarios where you might not have Manage rights). [Sample here](http://github.com/Azure/azure-webjobs-sdk-samples/blob/master/BasicSamples/ServiceBus/Functions.cs#L71)
* Misc. bug fixes