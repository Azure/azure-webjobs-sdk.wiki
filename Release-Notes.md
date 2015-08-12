Below are the main features/bug fixes in the most recent releases.

## v1.1.0-alpha1 (See [Azure blog post](https://azure.microsoft.com/blog/2015/07/16/extensible-triggers-and-binders-with-azure-webjobs-sdk-1-1-0-alpha1/))

* **Extensibility Model for Triggers / Binders**
  * Allows custom triggers/binders to be authored by 3rd parties

## v1.1.0-alpha2

* **Singleton**
* **Logging/Tracing Extensibility**
  * Allow custom TraceWriters to be plugged into the host via JobHostConfiguration.Tracing
  * Allow the Console output TraceLevel to be customized via JobHostConfiguration.Tracing.ConsoleLevel
* **ServiceBus Messaging improvements**
  * Allow deep customization of Message processing via ServiceBusConfiguration.MessagingProvider
  * Support message processing concurrency by default (previously there was no concurrency)
  * Easy customization of OnMessageOptions via ServiceBusConfiguration.MessageOptions