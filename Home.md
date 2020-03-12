# Interview Questions
## C#
### Basics
1. Describe differences between `reference` and `value` types.
1. Where in the memory are stored `reference` and `value` types?
1. Can we create our own `value` type?
1. Does value type support `inheritance`?
1. Can value type implement an `interface`?
1. Can you override default, parameterless constructor of a `value` type?
1. Which kind of type is `string`?
1. Can a `string` be modified? 
1. When would you use a `StringBuilder`?
1. What are the differences between an `interface` and an `abstract class`?
1. In which ways can you implement multiple `interfaces` which have common method signature?
1. Describe `polymorphism`.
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
1. Describe `yield return` and `yield break`.
1. Describe difference between `IEnumerable` and `IList` (or array), explain deferred execution.
1. Describe difference between `IEnumerable` and `IQueryable`.
1. Explain difference between `throw` and `throw ex`.
1. When should you throw an `exception`? Is there any downside to `exception` driven development?
1. How can you ensure that certain code will always be called, regardless of exception being thrown?
1. Does order in catching exceptions matter?
1. Which type would you use to store a monetary value?
### Asynchronous
1. Describe mechanism of `async` and `await`.
1. Can you await `async void` method?
1. Is there possibility to creating a `deadlock` when using `tasks`? How can you void it?
1. Describe `ConfigureAwait`.
1. How can you perform some action after task finishes without awaiting for its completion? 
1. When using `ContinueWith`, can you choose to run your continuation only when `task` has completed successfully?
1. How can you cancel a `task`?
1. You have started multiple `tasks` without awaiting them, how can you wait for all of them?
1. Describe `TaskCompletionSource` and when it can be useful.
### Memory
1. Explain `Garbage Collector`, Small object heap, large object heap.
1. Describe difference between `IDisposable` and `finalizer`.
1. Can `finalizer` execute exactly the same logic as `Dispose` method?
1. Describe `using block`, how is it working underneath.
1. Describe `Lazy<T>`.
1. Is `memory leak` possible in .net? Provide examples if possible.
1. Describe `WeakReference` and when it could be useful.
### Reflection
1. Define `reflection`, provide some examples of its possibilities.
1. Are there any downsides to `reflection`?
1. Where `reflection` can be useful?
1. Describe `dynamic` type.
1. Explain difference between `anonymous` and `dynamic` types.
1. Can single variable of a `dynamic type` store different types of data?
1. Describe `ExpandoObject`.
1. Explain `attributes`.
1. What kind data can be passed into attributes? 
1. Where is stored information set in attributes?
### Patterns and architecture
1. Explain SOLID.
1. Explain TDD, have you used it?
1. Explain Domain Driven Design.
### Tests
1. Describe differences between unit and integration tests.
1. Should you unit test in isolation?
1. How can you unit test in isolation?
### Version System Control
1. What is `git`?
1. Difference between `centralized` and `decentralized` VSC, which one is `git`?
1. Difference between `merge` and `rebase`.
1. Explain branches in git or in general VSC.
1. Can there be any problems while merging changes with other developers?
1. If you're working on some long task, when would you try to rebase on main branch? How often would you do that?
1. Did you perform code reviews? How did that look like?

## Xamarin
### General
1. Differences between `Xamarin.Forms` and `Xamarin Native` and when to use which?
1. `MVVM` - what it is (layers) and how to use it in native project (popular frameworks - bindings, converters etc.).
1. Explain difference between `emulator` and `simulator`.
1. How to decrease Xamarin app size?
1. Possible problems with `linker` and how to resolve it?
1. Describe `navigation` in Android and iOS (`Fragments`, `Activities`, `ViewControllers`, `Storyboards`)
1. Memory problems - how to investigate?
1. Can a list contain different types of cell? How to implement it?
1. Is it possible to use Java library in Xamarin.Android and Objective-C/Swift libraries in Xamarin.iOS?
1. What layout elements would you use to implement such view (show some design)?
### Android
1. `ListView` vs `RecyclerView`
1. Layouts types on android
1. `ConstraintLayout` - guidelines vs barriers, groups
1. `MultiDex`
1. `Activity` vs `fragment`
1. How to get access to single item in `recycler view` from code?
1. You need to get info about `battery status` in the device? What mechanism can you use?
1. Which tool would you use to see why your views are layouted incorrectly.
1. `ProGuard`
1. `Support Library`
1. When to use merge
1. When to use include
### iOS
1. What is `Provisioning Profile`?
1. What is `AutoLayout`?
1. What’s the difference between the `frame` and the `bounds`?
1. Is there any limitation in `reflection` in Xamarin.iOS? Emit, access to non-public api.
1. `Size classes`
1. How to get access to view/controls created in Interface Builder in c#?

