# Async/Await
## References
- Github Copilot

## Notes
### Basics of Async/Await
**Async/await** is used to write C# code that looks and reads like synchronous code. 

- Synchronous code: Executes line-by-line.
- Asynchronous code: Can start a long-running operation and move on to other work while waiting. Execution resumes when the operation completes.

`async` keyword marks a method that can perform asynchronous operations

`await` keyword pauses execution at that point until an asynchronous operation completes

`Task<T>` and `Task` represent future results of async work

```csharp
// Synchronous version (BLOCKING)
public string FetchDataSync()
{
    System.Threading.Thread.Sleep(2000); // Simulates network delay
    return "Data fetched!";
}

public void SyncApproach()
{
    Console.WriteLine("Starting fetch...");
    string result = FetchDataSync(); // Program waits here for 2 seconds
    Console.WriteLine(result);
    Console.WriteLine("Done!");
}

// Asynchronous version (NON-BLOCKING)
public async Task<string> FetchDataAsync()
{
    await Task.Delay(2000); // Simulates network delay
    return "Data fetched!";
}

public async Task AsyncApproach()
{
    Console.WriteLine("Starting fetch...");
    string result = await FetchDataAsync(); // Waits, but thread is free for other work
    Console.WriteLine(result);
    Console.WriteLine("Done!");
}

// Usage
public static async Task Main(string[] args)
{
    await new Program().AsyncApproach();
}
```
#### Common Mistakes
- Forgetting `await` - if task is created but not awaited, the method will return immediately without waiting
- Blocking async code with `.Result()` or `.Wait()` - this defeats the purpose of asynchronous code and blocks the thread
- `async void` (except for event handlers) - hard to track when `async void` methods complete, and exceptions are hard to catch. It is 
 best to use `async Task` or `async Task<T>`


 ### Parallel Async Operations with `Task.WhenAll()` and `Task.WhenAny()`

When you have multiple async operations, they can be run either sequentially or parallelly. 

Sequential: one after another. Simple, but slower. Total time is Task 1 + Task 2 + Task 3.

Parallel: all at once. Much faster for I/O bound opterations. Tasks start simultaneously, so total time is longest task duration.

`Task.WhenAll()` - wait for all tasks to complete
`Task.WhenAny()` - wait for the first task to complete

```csharp
// Sequential: Takes ~4500ms (1500 + 1500 + 1500)
public async Task SequentialFetch()
{
    await FetchUserAsync(1);  // 1500ms
    await FetchUserAsync(2);  // 1500ms
    await FetchUserAsync(3);  // 1500ms
}

// Parallel with WhenAll: Takes ~1500ms (all run simultaneously)
public async Task ParallelFetch()
{
    Task task1 = FetchUserAsync(1);
    Task task2 = FetchUserAsync(2);
    Task task3 = FetchUserAsync(3);

    await Task.WhenAll(task1, task2, task3);
}

// Parallel with WhenAny: Takes ~1500ms (stops at first completion)
public async Task FirstAvailableFetch()
{
    Task task1 = FetchUserAsync(1);
    Task task2 = FetchUserAsync(2);
    Task task3 = FetchUserAsync(3);

    Task firstCompleted = await Task.WhenAny(task1, task2, task3);
    // Continue with just the first result
}
```

#### Common Mistakes
- awaiting in the loop - this kills parallelism
- not handling exceptions in `Task.WhenAll()`
- forgetting to await the result from `Task.WhenAny()`

