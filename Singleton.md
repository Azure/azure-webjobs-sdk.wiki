> **NOTE: This page is superseded by documentation on the docs.microsoft.com site:** [How to use the WebJobs SDK - Singleton attribute](https://docs.microsoft.com/azure/app-service/webjobs-sdk-how-to#singleton-attribute)

## Overview

The WebJobs SDK facilitates common **distributed locking** scenarios via its `SingletonAttribute`. You can simply apply `SingletonAttribute` to a job function to ensure that all invocations of that function will be **serialized**, even across scaled out instances. This is useful if your function needs to access other distributed resources or perform other operations that should not/cannot be performed concurrently.

```csharp
[Singleton]
public static async Task ProcessImage([BlobTrigger("images")] Stream image)
{
     // Process the image
}
```

In this example, only a single instance of the `ProcessImage` function will run at any given time. When the function is triggered by a new image being added to the `images` container, the runtime will first attempt to acquire the lock (blob lease). Once acquired, the lock is held (and the blob lease is renewed) for the duration of the function execution, ensuring no other instances will run. If another function instance is triggered while this function is running it will wait for the lock, periodically polling for it.

Singleton uses [Azure Blob Leases](http://justazure.com/azure-blob-storage-part-8-blob-leases/) under the covers to implement distributed locking. All of the complexities of managing the blob leases, lease renewals, etc. are handled by the SDK.

Singleton lock details are also shown in the **WebJobs Dashboard**, including the current lock status for an in progress function execution, as well as how long the function waited for the lock before acquiring it. You can use these details to view and manage lock contention.

![image](https://cloud.githubusercontent.com/assets/1056548/12207845/d1773bae-b5fd-11e5-8c67-6d41788126fa.jpg)

As with regular in process thread concurrency management (e.g. via C# `lock`), you need to think carefully about **lock contention**, and design your system in a way that minimizes contention as much as possible.

Not concurrency scenarios will require use of Singleton. Some triggers have *inherent support* for concurrency management via their configuration settings. In such cases it will likely be more efficient for you to use the inbuilt support. You can use those settings to ensure that your function runs singleton on a **single instance**. To ensure only a single instance of the function is running **across scaled out instances**, in addition you can apply a listener level Singleton lock on the function (e.g. `[Singleton(Mode = SingletonMode.Listener)]`). The configuration knobs for some of the triggers are:

* **QueueTrigger** - You can set `JobHostConfiguration.Queues.BatchSize` to 1
* **ServiceBusTrigger** - You can set `ServiceBusConfiguration.MessageOptions.MaxConcurrentCalls` to 1
* **FileTrigger** - You can set `FileProcessor.MaxDegreeOfParallelism` to 1

However, for triggers that don't support concurrency control inherently, or if you want to do more advanced locking via Singleton scopes (see below), Singleton is the right way to go.

## Scenarios

### Scope Values

You can specify a **scope expression/value** on the Singleton which will ensure that all executions of the function at that scope will be serialized. Implementing more granular locking in this way can allow for some level of parallelism for your function, while serializing other invocations as dictated by your requirements. For example, in the following example the scope expression binds to the `Region` value of the incoming message. If the queue contains 3 messages in Regions "East", "East" and "West" respectively, then the messages that have region "East" will be executed as serially while the message with region "West" will be executed in parallel with those.

```csharp
[Singleton("{Region}")]
public static async Task ProcessWorkItem([QueueTrigger("workitems")] WorkItem workItem)
{
     // Process the work item
}

public class WorkItem
{
     public int ID { get; set; }
     public string Region { get; set; }
     public int Category { get; set; }
     public string Description { get; set; }
}
```

### Locking Across Different Functions

In addition to using Singleton locks scoped to a single function, you can also declare locks that work **across multiple functions**. In this example we show two functions that can be triggered independently, but we want to ensure that only one of them runs at any given time:

```charp
[Singleton("ItemsLock", SingletonScope.Host)]
public static void AddItem([QueueTrigger("add-item")] string message)
{
     // Perform the add operation
}

[Singleton("ItemsLock", SingletonScope.Host)]
public static void RemoveItem([QueueTrigger("remove-item")] string message)
{
     // Perform the remove operation
}
```

The default scope for a lock is `SingletonScope.Function` meaning the lock scope (the blob lease path) is tied to the fully qualified function name. To lock across functions, you need a lock that is **shared**. To do this, you specify `SingletonScope.Host` and use a descriptive scope ID name that is meaningful and the same across all the functions (in this example "ItemsLock"). You'll want to choose a scope ID value that is unique to each scenario.

## Viewing Lease Blobs

All the lease blobs used by Singleton can be found in the `azure-webjobs-host` container in your storage account under path "locks". For example, the lease blob path for the first `ProcessImage` example above might be `locks/061851c758f04938a4426aa9ab3869c0/WebJobs.Functions.ProcessImage`. All paths will include the JobHost ID, in this case 061851c758f04938a4426aa9ab3869c0.

## Listener Locks

By default all Singleton locks use mode `SingletonMode.Function`. Singleton also supports `SingletonMode.Listener` for triggered functions. This lock type ensures that the **listener** for the triggered function (e.g. a queue listener) will only run on a single instance. Listener locks are acquired on startup of the JobHost. If 3 scaled out instances all start at the same time, only one of the instances will acquire the lock and only one listener will start. A good example of this is the `TimerTrigger` extension used for functions invoked on a CRON schedule. You only want a single instance of your scheduled function running across instances. `TimerTrigger` uses an implicit listener lock behind the scenes to accomplish this. More details on this can be found [here](https://github.com/Azure/azure-webjobs-sdk-extensions/wiki/TimerTrigger).