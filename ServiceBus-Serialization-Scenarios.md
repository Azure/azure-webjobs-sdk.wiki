If you are using a ServiceBus trigger or binding in your function, it can be useful to understand how the BrokeredMessage serialization/deserialization works. It's important that BrokeredMessages have the proper ContentType and serialization technique so that functions can construct the types you need correctly. If you have type mismatches, you can see an error message like one of the following:

- `System.Runtime.Serialization: The input source is not correctly formatted.`
- `System.Runtime.Serialization: Expecting element '{Some.Type}' from namespace 'http://some.schema.org/'.. Encountered 'Element'  with name '{Some.Other.Type}', namespace 'http://some.otherschema.org'.`
- `mscorlib: Unable to translate bytes [99] at index 61 from specified code page to Unicode.`

# Concepts
We'll refer back to these concepts in the rest of this topic:

### Creating a `BrokeredMessage` with the `DataContractSerializer`
```
// send a custom Serializable type in a message
BrokeredMessage message = new BrokeredMessage(new MessageType());

// send a json string in a message
BrokeredMessage message = new BrokeredMessage("{'prop':'value'}");
```
This is the easiest way to create a `BrokeredMessage` and works if you know the consumer of the message will use `message.GetBody<MessageType>()` or `message.GetBody<string>()` to deserialize the message. Note that the consumer of the message must have access to `MessageType` (the full type name must match), which is typically done by sharing the assembly.

### Creating a `BrokeredMessage` with a `MemoryStream`
```
byte[] bytes = Encoding.UTF8.GetBytes("{'prop':'value'}");
MemoryStream stream = new MemoryStream(bytes, writable: false);
BrokeredMessage message = new BrokeredMessage(stream) { ContentType = "application/json" });
```
This copies the string, as a byte array, directly into the message. The consumer of the message needs to know that it should read the content as a `Stream` and convert it to the appropriate type. For a `string` message, this looks like:

```
Stream stream = message.GetBody<Stream>();
using (TextReader reader = new StreamReader(stream, StrictEncodings.Utf8))
{
    string messageContents = await reader.ReadToEndAsync();
}
```

### `BrokeredMessage.ContentType`
A `BrokeredMessage` can have a `ContentType`, like `application/json`. This value can provide a hint to the message consumer as to how the message should be read. For example, if a message has `text/plain` as the `ContentType`, the message consumer knows to try to read the message as a Stream and convert it into a string.

# ServiceBus Triggers
When using a ServiceBus Trigger, you can bind to a few different types:
- `BrokeredMessage` -- This isn't very interesting as the BrokeredMessage is delivered directly to you and should not have any serialization issues.
- `string`
- `byte[]`
- Any type you define, which we'll refer to as `UserType`

### Using a `string` in a ServiceBus trigger
```
public static void ServiceBusTriggerFunction([ServiceBusTrigger("myqueue")] string message) { }
```
Messages created with both `DataContractSerializer` and `Stream` are honored. The `ContentType` does not come into play. This was improved with commit https://github.com/Azure/azure-webjobs-sdk/issues/905 and earlier versions may see different behavior.

### Using a `byte[]` in a ServiceBus trigger
```
public static void ServiceBusTriggerFunction([ServiceBusTrigger("myqueue")] byte[] message) { }
```
If the message was created as a `Stream`, it must specify a `ContentType` of `application/octet-stream`, `application/json`, or `text/plain`. If there is a different (or empty) `ContentType`, the message is assumed to require the `DataContractSerializer`. If there is a mismatch between the message writer and the message reader there will either be an exception thrown or the byte array will not match the original value.

### Using a `UserType` in a ServiceBus trigger
```
public static void ServiceBusTriggerFunction([ServiceBusTrigger("myqueue")] UserType message) { }
```
Using a concrete type is required when performing parameter binding. There are two ways for messages to be created to have them read as custom types:

1. Creating a `BrokeredMessage` with a `Stream` that contains a JSON object and a `ContentType` of `application/json`: https://github.com/Azure/azure-webjobs-sdk/wiki/ServiceBus-Serialization-Scenarios#creating-a-brokeredmessage-with-a-memorystream
2. Creating a `BrokeredMessage` with the `DataContractSerializer` and having a `ContentType` of anything other than `application/json`: `new BrokeredMessage(new MessageType())`

Note that https://github.com/Azure/azure-webjobs-sdk/issues/979 was created to add a third option: `new BrokeredMessage("{'prop':'value'}") { ContentType = "application/json" }`

