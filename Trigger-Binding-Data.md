The various trigger bindings make many interesting trigger value metadata values available as part of the binding process. The [Azure WebJobs Cheat Sheet](https://docs.microsoft.com/azure/app-service/media/web-sites-create-web-jobs/webjobs-sdk-quick-reference-1.png) describes some of this for the core Queue/Blob bindings. For example, this function is binding to the message `id` and `dequeueCount` properties:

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

### Binding Expressions
Properties with an `[AutoResolve]` attribute support binding expressions.  The expressions allow nested `{}` and `%%` pairs. `{}` refers to the binding data. `%%` refers `INameResolver` which generally means an application setting. 

In the following expression: 
```
foo-{a.b}-%c%
```
`{a.b}` will get substituted by reading 'a' from binding data, and then deference property 'b'. 
`%c%` will get substituted by reading application setting 'c'. 

For example, if the binding data 'a' is a nested object `{ b : 12 }`, and application setting 'c' is `xyz`, then the expression above resolves to `foo-12-xyz`

#### Built In System Binding Data
By default, binding data includes a 'sys' object, which is defined [here](https://github.com/Azure/azure-webjobs-sdk/blob/86cb51ff269bfcab802c061ae8131174f0848f5c/src/Microsoft.Azure.WebJobs.Host/Bindings/SystemBindingData.cs). That provides access to several properties:
1. MethodName  - resolves to the current method name. In C#, this is MethodInfo.Name, and not the classname.
2. RandGuid - a new random guid. 
3. UtcNow - resolves to DateTime.UtcNow. 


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

* **BlobTrigger**- the triggering blob path
* **Uri**
* **Properties**
* **Metadata**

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

* **PartitionContext**- the [PartitionContext](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicebus.messaging.partitioncontext) instance.
* **PartitionKey**
* **Offset**
* **SequenceNumber**
* **EnqueuedTimeUtc**
* **Properties**
* **SystemProperties**


