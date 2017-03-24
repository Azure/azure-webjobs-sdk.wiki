The various trigger bindings make many interesting trigger value metadata values available as part of the binding process. The [Azure WebJobs Cheat Sheet](http://go.microsoft.com/fwlink/?LinkID=524028&clcid=0x409) describes some of this for the core Queue/Blob bindings. For example, many queue message properties can be bound to directly. For example, this function is binding to the message `id` and `dequeueCount` properties:

```csharp
public static void ProcessMessage(
    [QueueTrigger("myqueue")] MyMessage message, string id, int dequeueCount)
{
    . . .
}
```

As another example, here is an EventHub function that binds to some of the [EventData](https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicebus.messaging.eventdata) properties:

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