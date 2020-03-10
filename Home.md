# Interview Questions
## C#
### Basics
1. Describe differences between `reference` and `value` types. 
1. Where in the memory are stored `reference` and `value` types?
1. Can we create our own `value` type?
1. Does value type support `inheritance`?
1. Can value type implement an `interface`?
1. Can you override default, parameterless constructor of a `value` type?
1. What are the differences between an `interface` and an `abstract class`?
1. In which ways can you implement multiple `interfaces` which have common method signature?
1. Describe `polymorphism`
1. Explain `virtual` methods, how can you override them?
1. Describe differences between `overriding`, `overloading` and `shadowing` (hiding).
1. Describe differences between `is`, `as` and `cast`.
1. Describe `Equals` and `GetHashcode`, is there any correlation between these methods?
1. Calculating `hashcode` should be based on what type of data?
1. Describe `generic` types.
1. Which `generic type constraints` do you know?
1. Is there any difference in a `static field` inside a `generic class` in contrast to `class`?
1. Explain `extension methods`.
1. Can `extension method` be called on variable which holds `null`?
1. Describe `yield return` and `yield break`
1. Describe difference between `IEnumerable` and `IList` (or array), explain deferred execution.
1. Describe difference between `IEnumerable` and `IQueryable`.
1. Explain difference between `throw` and `throw ex`.
1. When should you throw an `exception`? Is there any downside to `exception` driven development?
1. How can you ensure that certain code will always be called, regardless of exception being thrown?
1. Does order in catching exceptions matter?
### Asynchronous
1. Describe mechanism of `async` and `await`
1. Can you await `async void` method?
1. Is there possibility to creating a `deadlock` when using `tasks`? How can you void it?
1. Describe `ConfigureAwait`
1. How can you perform some action after task finishes without awaiting for its completion? 
1. When using `ContinueWith`, can you choose to run your continuation only when `task` has completed successfully?
1. How can you cancel a `task`?
1. You have started multiple `tasks` without awaiting them, how can you wait for all of them?
1. Describe `TaskCompletionSource` and when it can be useful.
### Memory
1. Explain `Garbage Collector`, Small object heap, large object heap.
1. Describe difference between `IDisposable` and `finalizer`
1. Can `finalizer` execute exactly the same logic as `Dispose` method?
1. Describe `using block`, how is it working underneath.
1. Describe `Lazy<T>`
1. Is `memory leak` possible in .net? Provide examples if possible.
1. Describe `WeakReference` and when it could be useful.
### Reflection
1. Define reflection, provide some examples of its possibilities.
