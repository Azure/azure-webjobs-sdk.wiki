EventHub is a queuing system designed for high throughput (1000s of messages a second). WebJobs has bindings to EventHub with similar semantics to how you bind to Azure Queues  or Service Bus Queues.  
See https://azure.microsoft.com/en-us/documentation/articles/event-hubs-api-overview/ for details on EventHubs. 

The bindings live in the WebJobs service bus extension, as EventHubs are part of ServiceBus. The bindings build on top of the existing EventHub client SDK.  You can refer to the underlying EventHub types:
- EventHubClient  for sending messages
- EventProcessorHost for listening on messages
- EventData as the "native" type for using a message. 

This means that EventHubTrigger directly inherits behavior from EventProcessorHost around partitions, affinity, load balancing, scale, etc. 

# Simple example
Here's a basic example of bindings. Just as with [Queue] bindings, the bindings will automatically JSON-serialized user-type, Payload, to and from the native type, EventData. 
SendEvents() will emit one message to the event hub. 
Trigger() will listen on one event and emit a new event with an incremented counter. 

Note this sample is binding against EventHubs without ever referring directly to the event hubs SDK. 

```csharp
        // Include WebJobs.ServiceBus extension to get [EventHub] and [EventHubTrigger] attributes. 

        public class BasicTest
        {
            public class Payload
            {
                public int Counter { get; set; }
            }
            public static void SendEvents([EventHub("MyHubName")] out Payload x)
            {
                x = new Payload { Counter = 100 };
            }

            public static void Trigger(
                [EventHubTrigger("MyHubName")] Payload x,
                [EventHub("MyHubName")] out Payload y)
            {
                x.Counter++;
                y = x;
            }
        }
```
# Configuration 
Provide the event hub connection strings to the initial JobHost Configuration object. 
AddSender() will initialize an EventHubClient. AddReceiver() will initialize an EventProcessorHost and use WebJob's ambient storage account. 

```CSharp
            var eventHubConfig = new EventHubConfiguration();
            string eventHubName = "MyHubName";
            eventHubConfig.AddSender(eventHubName, "Endpoint=sb://test.servicebus.windows.net/;SharedAccessKeyName=SendRule;SharedAccessKey=xxxxxxxx");
            eventHubConfig.AddReceiver(eventHubName, "Endpoint=sb://test.servicebus.windows.net/;SharedAccessKeyName=ReceiveRule;SharedAccessKey=yyyyyyy");

            config.UseEventHub(eventHubConfig);
            JobHost host = new JobHost(config);

```

You can also do advanced configuration to directly supply an EventHubClient or EventProcessHost object directly to the configuration. 

```CSharp
            var eventHubConfig = new EventHubConfiguration();
            string eventHubName = "MyHubName";
            EventHubClient myClient = ... ; // create the client yourself
            eventHubConfig.AddEventHubClient(eventHubName, myClient);

            EventProcessorHost myListener = ...; // create the listener yourself
            eventHubConfig.AddEventProcessorHost(eventHubName, myListener);
```

# Receiving events 
Use the [EventTrigger] attribute to listen on queues. 
Depending on your function signature, you can receive a batch of messages or a single message. Use a batch signature to handle high throughput. 

Examples of bindings to receive one event:
```CSharp
void HandleOne([EventHubTrigger("MyHub")] EventData event); // using the EventHub SDK's native message type
void HandleOne([EventHubTrigger("MyHub")] string event); // as a string 
void HandleOne([EventHubTrigger("MyHub")] MyUserType event); // as a poco, via JSON serialization
```

Or receiving a batch of events. This is important if you need to handle a high volume of events
```CSharp
void HandleBatch([EventHubTrigger("MyHub")] EventData[] events); 
void HandleBatch([EventHubTrigger("MyHub")] string[] events); 
void HandleBatch([EventHubTrigger("MyHub")] MyUserType[] events); 
```

WebJobs SDK will checkpoint the context after the batch is handled. 

## Double-processing
In theory, events can be processed more than once (similar to Azure Queue messages). This should not happen in "normal", low throughput scenarios. But this happens if PartitionContext.CheckpointContext() is not called. That in turn can happen if:

1. The machine crashes before making the call. (An easy way to repro this would be an [EventHubTrigger] function who's body has a hard Terminate) call). 
2. The machine can't make the network call to CheckpointContext(). Perhaps there's too much I/O and it's starving the machine from making the network call. Or perhaps there are other network or storage failures preventing the call. 
3. The machine loses the EventProcessorHost lease on the partition. EventProcessHost maintains a lease on the partition, and the lease is continually renewed by a background thread. If the worker is too CPU straddled, perhaps the background thread fails to renew. 
4. If the user function fails, it may get retried. 

In general, if events are getting double processed, it may mean you need to scale up the number of workers. 


# Sending Events
Use the [Event] attribute to send messages out to an event hub. 

All the output bindings eventually boil down to calling IAsyncCollector<EventData>

Binding via out parameters to send a single event 
```csharp
void SendOne([EventHub("MyHub")] out EventData output);
void SendOne([EventHub("MyHub")] out string output);
void SendOne([EventHub("MyHub")] out MyUserType output);
```

Binding via an out-array to send multiple events 
```csharp
void SendBatch([EventHub("MyHub")] out EventData[] output);
void SendBatch([EventHub("MyHub")] out string[] output);
void SendBatch([EventHub("MyHub")] out MyUserType[] output);
```

Binding via the Collector interfaces. These compose with the element types above. 
```csharp
Task SendBatchAsync([EventHub("MyHub")] IAsyncCollector<EventData> output);
void SendBatch([EventHub("MyHub")] ICollector<EventData> output);

Task SendBatchAsync([EventHub("MyHub")] IAsyncCollector<string> output);
void SendBatch([EventHub("MyHub")] ICollector<MyUserType> output);
```

For model binding, pick the signature that's right for you.