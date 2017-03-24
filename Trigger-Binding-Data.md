The various trigger bindings make many interesting trigger value metadata values available as part of the binding process. The [Azure WebJobs Cheat Sheet](http://go.microsoft.com/fwlink/?LinkID=524028&clcid=0x409) describes some of this for the core Queue/Blob bindings. For example, this function is binding to the message `id` and `dequeueCount` properties:

```csharp
public static void ProcessMessage(
    [QueueTrigger("myqueue")] MyMessage message, string id, int dequeueCount)
{
    . . .
}
```

As another example, here are two EventHub functions that bind to some of the [EventData](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicebus.messaging.eventdata) properties:

```csharp
public static void ProcessEvent(
    [EventHubTrigger("myhub")] MyEvent evt, 
    string partitionKey, DateTime enqueuedTimeUtc, 
    IDictionary<string, object> properties,
    IDictionary<string, object> systemProperties)
{
    . . .
}

public static void ProcessMultipleEvents(
    [EventHubTrigger("myhub")] MyEvent[] events,
    string[] partitionKeyArray, DateTime[] enqueuedTimeUtcArray, 
    IDictionary<string, object>[] propertiesArray,
    IDictionary<string, object>[] systemPropertiesArray)
{
    . . .
}
```

In the second example above, when using the EventHub trigger array binding, metadata values are also bound as **arrays**.

In addition to being able to bind to these values as explicit method parameters, you can also bind to these values in the binding expressions of other bindings.

Following is a list of the binding metadata values for the various triggers. In the lists, the case insensitive name for the binding data is given (i.e. when binding as a parameter, you can case as `dequeueCount`).

### QueueTrigger

For descriptions of these property values/types, see [CloudQueueMessage](https://msdn.microsoft.com/library/azure/microsoft.windowsazure.storage.queue.cloudqueuemessage.aspx?f=255&mspperror=-2147217396#Anchor_3) documentation.

* **QueueTrigger** - triggering message content if a valid string
* **DequeueCount**
* **ExpirationTime**
* **Id**
* **InsertionTime**
* **NextVisibleTime**
* **PopReceipt**

### BlobTrigger

For descriptions of these property values/types, see [CloudBlob](https://msdn.microsoft.com/en-us/library/azure/microsoft.windowsazure.storage.blob.cloudblob.aspx) documentation.

* **BlobTrigger **- the triggering blob path
* TODO - we'll be adding more properties soon (https://github.com/Azure/azure-webjobs-sdk/issues/1083)

### ServiceBusTrigger

For descriptions of these property values/types, see [BrokeredMessage](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicebus.messaging.brokeredmessage) documentation.

* **DeliveryCount**
* **DeadLetterSource**
* **ExpiresAtUtc**
* **EnqueuedTimeUtc**
* **MessageId**
* **ContentType**
* **ReplyTo**
* **SequenceNumber**
* **To**
* **Label**
* **CorrelationId**
* **Properties**

### EventHubTrigger

For descriptions of these property values/types, see [EventData](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicebus.messaging.eventdata) documentation.

* **PartitionContext **- the [PartitionContext](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicebus.messaging.partitioncontext) instance.
* **PartitionKey**
* **Offset**
* **SequenceNumber **
* **EnqueuedTimeUtc**
* **Properties**
* **SystemProperties**


