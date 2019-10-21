🚧 **This features is still in preview. Please be cautious using this in production applications.** 🚧

## Overview

Function Filters provide a way to customize the WebJobs execution pipeline with your own logic. Filters are very similar in to [ASP.NET Filters](https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/filters). They can be implemented as declarative attributes that can be applied to your job functions/classes.

Filters allow you to encapsulate common logic to be shared across many different functions. They also allow you to centralize logic for cross cutting concerns (e.g. validation, logging, error handling, etc.).

Here's an example that shows both a method level Invocation Filter as well as an Exception Filter specified at the class level:

```csharp
[ErrorHandler]
public static class Functions
{
    public static void BlobTrigger(
        [BlobTrigger("test")] string blob)
    {
        Console.WriteLine("Processed blob: " + blob);
    }

    [WorkItemValidator]
    public static void ProcessWorkItem(
        [QueueTrigger("test")] WorkItem workItem)
    {
        Console.WriteLine($"Processed work item {workItem.ID}");
    }
}
```