Below are the main features/bug fixes in the most recent releases.

## v1.1.0-alpha1 (See [Azure blog post](https://azure.microsoft.com/blog/2015/07/16/extensible-triggers-and-binders-with-azure-webjobs-sdk-1-1-0-alpha1/))

* **Extensibility Model for Triggers / Binders**
  * Allows custom triggers/binders to be authored by 3rd parties (for examples see the [azure-webjobs-sdk-extensions repo](https://github.com/Azure/azure-webjobs-sdk-extensions))
* New **TimerTrigger** binding for scheduled jobs
* New **FileTrigger** binding for triggering based on file system events (includes File binding)

## v1.1.0-alpha2

* **Singleton**
  * New **SingletonAttribute** job function attribute that supports function serialization (distributed locking)
  * Singleton lock can be based on a custom scope, which can come from path binding (i.e. from trigger data)
  * Support for Singleton listeners (i.e. a binding can declare it's listener Singleton)
* **Logging/Tracing Extensibility**
  * Allow custom **TraceWriters** to be plugged into the host via JobHostConfiguration.Tracing
  * Allow the Console output TraceLevel to be customized via JobHostConfiguration.Tracing.ConsoleLevel
  * Added a new **TraceWriter binding** (similar to TextWriter) that allows functions to bind to the TraceWriter
* **ServiceBus Messaging improvements**
  * Allow deep customization of Message processing via ServiceBusConfiguration.**MessagingProvider**
  * MessagingProvider supports customization of the ServiceBus MessagingFactory and NamespaceManager
  * A new **MessageProcessor** strategy pattern allows you to specify a processor per queue/topic
  * Support message processing **concurrency** by default (previously there was no concurrency)
  * Easy customization of **OnMessageOptions **via ServiceBusConfiguration.MessageOptions
* Lowered the JobHostQueuesConfiguration.**MaxPollingInterval** to 100ms (from 2 seconds)