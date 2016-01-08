# Overview

The WebJobs SDK facilitates common **distributed locking** scenarios via its `SingletonAttribute`. You can simply apply `SingletonAttribute` to a job function as follows to ensure that all invocations of that function will be serialized, even across scaled out instances. This is useful if your function needs to access other distributed resources or perform other operations that should not/cannot be performed concurrently.

```csharp
[Singleton]
public static async Task ProcessImage([BlobTrigger("images")] Stream image)
{
     // Process the image
}
```

In this example, only a single instance of the `ProcessImage` function will run at any time. When the function is triggered by a new image being added to the `images` container, the runtime will first attempt to acquire the lock (blob lease). Once acquired, the lock is held (and the blob lease is renewed) for the duration of the function execution, ensuring no other instances will run. If another function instance is triggered while this function is running it will wait for the lock, periodically polling for it.

Singleton uses [Azure Blob Leases](http://justazure.com/azure-blob-storage-part-8-blob-leases/) under the covers to implement distributed locking. All the complexities of managing the blob leases, lease renewals, etc. are handled by the SDK.

Singleton lock details are also shown in the WebJobs Dashboard, including the current lock status, as well as how long the function waited for the lock before acquiring it.

# Scenarios

## Scope Values

You can specify a **scope expression/value** on the Singleton which will ensure that all executions of the function at that scope will be serialized. For example, in the following example the scope expression binds to the `Region` value of the incoming message. If the queue contains 3 messages in Regions "East", "East" and "West" respectively, then the messages that have region "East" will be executed as serially while the message with region “West” will be executed in parallel with those.

```csharp
        [Singleton("{Region}")]
        public static async Task ProcessWorkItem(
            [QueueTrigger("workitems")] WorkItem workItem)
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

## Locking Across Different Functions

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

The default scope for a lock is `SingletonScope.Function' meaning the lock scope (the blob lease path) is tied to the fully qualified function name. To lock across functions, you need a lock that is **shared**. To do this, you specify `SingletonScope.Host` and use a descriptive scope ID name that is meaningful and the same across all the functions (in this example "ItemsLock").

# Viewing Lease Blobs

All the lease blobs used by Singleton can be found in the `azure-webjobs-host` container in your storage account under path "locks". For example, the lease blob path for the first `ProcessImage` example above might be `locks/061851c758f04938a4426aa9ab3869c0/WebJobs.Functions.ProcessImage`. All paths will include the JobHost ID, in this case 061851c758f04938a4426aa9ab3869c0.

# Listener Locks

