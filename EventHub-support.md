EventHub is a queuing system designed for high throughput (1000s of messages a second). WebJobs has bindings to EventHub with similar semantics to how you bind to Azure Queues  or Service Bus Queues.  
See https://azure.microsoft.com/en-us/documentation/articles/event-hubs-api-overview/ for details on EventHubs. 

The bindings live in the service bus extension, as EventHubs are part of ServiceBus. The bindings build on top of the existing EventHub client SDK.  You can refer to the underlying EventHub types:
- EventHubClient  for sending messages
- EventProcessorHost for listening on messages
- EventData as the "native" type for using a message. 

# Simple example
Here's a basic example of bindings. Just as with [Queue] bindings, the bindings will automatically JSON-serialized user-type, Payload, to and from the native type, EventData. 
SendEvents() will emit one message to the event hub. 
Trigger() will listen on one event and emit a new event with an incremented counter. 

Note this sample is binding against EventHubs without ever referring directly to the event hubs SDK. 

```csharp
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


# Receiving events 
Use the [EventTrigger] attribute to listen on queues. 
Depending on your function signature, you can receive a batch of messages or a single message. Use a batch signature to handle high throughput. 



# Sending Events
Use the [Event] attribute to send messages out to an event hub. 

