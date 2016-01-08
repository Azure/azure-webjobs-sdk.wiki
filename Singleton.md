# Overview

The WebJobs SDK facilitates common distributed locking scenarios via its `SingletonAttribute`. You can simply apply `Singleton` to a job function as follows to ensure that all invocations of that function will be serialized, even across scaled out instances. This is useful if your function needs to access other distributed resources or perform other operations that should not/cannot be performed concurrently.

```csharp
[Singleton]
public static async Task ProcessImage([BlobTrigger("images")] Stream image)
{
     // Process the image
}
```

In this example, only a single instance of the `ProcessImage` function will run at any time. When the function is triggered by a new image being added to the `images` container, the runtime will first attempt to acquire the lock (blob lease). Once acquired, the lock is held (and the blob lease is renewed) for the duration of the function execution, ensuring no other instances will run. If another function instance is triggered while this function is running it will wait for the lock, periodically polling for it.

Timer Trigger now uses this singleton feature to ensure that only instance of the Timer Trigger fires when you scale out your workload to multiple instances. I.e., for a scheduled job, you don’t want multiple scaled out instances to be invoked for each schedule occurrence – you only want to be notified once.

Singleton uses [Azure Blob Leases](http://justazure.com/azure-blob-storage-part-8-blob-leases/) under the covers to implement distributed locking. All the complexities of managing the blob leases, lease renewals, etc. are handled by the SDK.

# Scenarios

## Scope Values

You can specify a **scope expression/value** on the Singleton which will ensure that all executions of the function at that scope will be serialized. For example, in the following example the scope expression binds to the `Region` value of the incoming message. If the queue contains 3 messages in Regions "East", "East" and "West" respectively, then the messages that have region "East" will be executed as serially while the message with region “West” will be executed in parallel with those.

```csharp
        [Singleton(@"{Region}")]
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