# Swift for Android developers: `async/await` and the main thread

If you know Kotlin coroutines, Swift's `async/await` will feel familiar. The ideas map almost one to one. The main difference is that Swift makes every suspension point visible, and the compiler enforces it.

## Coroutines → `async/await`

In Kotlin:

```kotlin
suspend fun fetchTrips(): List<Trip> { … }

lifecycleScope.launch {
    val trips = api.fetchTrips()
    adapter.submitList(trips)
}
```

In Swift:

```swift
func fetchTrips() async -> [Trip] { … }

Task {
    let trips = await api.fetchTrips()
    self.trips = trips
    tableView.reloadData()
}
```

The translation:

| Kotlin | Swift |
|---|---|
| `suspend fun` | `func … async` |
| `launch { }` | `Task { }` |
| calling a `suspend fun` | `await` in front of the call |
| `Dispatchers.Main` | `@MainActor` |

## You can't forget `await`

In Kotlin, calling a suspend function looks like any other call. In Swift, leaving out `await` doesn't compile:

```
error: expression is 'async' but is not marked with 'await'
```

And `await` is only allowed inside an async context, such as a `Task` or another `async` function. So you can't accidentally block the main thread by calling an async function from ordinary code. The compiler stops you first.

## Which thread does it run on?

In a UIKit app, `UIViewController` is marked `@MainActor`. A `Task` started inside it runs on the main thread, much like `lifecycleScope.launch` defaults to `Dispatchers.Main`.

- At `await`, the task **pauses without blocking** the main thread. The UI stays responsive while the work happens elsewhere.
- When the result comes back, the task **resumes on the main thread**, so updating the table view is safe.

That replaces the older pattern you'll still see in mature codebases:

```swift
api.fetchTrips { result in
    DispatchQueue.main.async {
        self.tableView.reloadData()
    }
}
```

## Try it in a playground

You can run this in Xcode with a fake network call:

```swift
import Playgrounds

func fetchTrips() async -> [String] {
    try? await Task.sleep(for: .seconds(1))   // pretend network delay
    return ["Otago", "Catlins"]
}

#Playground {
    Task {
        print("Fetching…")
        let trips = await fetchTrips()
        print("Got \(trips)")
    }
}
```

## Takeaway

If you're comfortable with coroutines, you already understand `async/await`. Swap `launch` for `Task`, mark suspension points with `await`, and let `@MainActor` keep UI updates on the main thread.
