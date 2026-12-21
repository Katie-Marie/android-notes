# Swift for Android developers: closures, ARC and `[weak self]`

Next up in learning iOS as an Android developer: closures. They look a lot like Kotlin lambdas, but they come with a memory-management catch that Kotlin's garbage collector usually hides from you.

## Closures are Swift's lambdas

In Kotlin:

```kotlin
val names = listOf("Otago", "Catlins", "Wanaka")
val long = names.filter { it.length > 6 }
```

In Swift:

```swift
let names = ["Otago", "Catlins", "Wanaka"]
let long = names.filter { $0.count > 6 }
```

`$0` is Swift's version of Kotlin's `it`.

The same closure can be written in three ways, from longest to shortest:

```swift
// Full form
let upper = names.map { (name: String) -> String in
    return name.uppercased()
}

// Types inferred, implicit return (the most common in real code)
let upper = names.map { name in name.uppercased() }

// Shorthand argument
let upper = names.map { $0.uppercased() }
```

The keyword `in` separates the closure's parameters from its body.

## Closures capture what they use

Like Kotlin lambdas, Swift closures capture the variables they use. Here's a typical UIKit pattern:

```swift
class TripViewController: UIViewController {
    var trips: [String] = []

    func loadTrips() {
        api.fetchTrips { result in
            self.trips = result
            self.tableView.reloadData()
        }
    }
}
```

The closure uses `self`, so it holds a **strong reference** to the view controller. To see why that matters, you need to know how Swift manages memory.

## ARC: reference counting, not garbage collection

Kotlin on Android has a garbage collector that tidies up unreachable objects later. Swift uses **ARC (Automatic Reference Counting)** instead:

- Every class object keeps a count of how many **strong** references point to it.
- When that count reaches 0, the object is destroyed straight away.

That's predictable and fast, but it means *you* have to avoid reference loops.

## What goes wrong

**Case 1: the closure outlives the screen.** The user taps back before `fetchTrips` finishes. The navigation stack drops its reference, but the closure still holds `self`. The view controller stays alive until the closure runs, then updates a table nobody can see. It isn't a crash, just wasted work.

**Case 2: a retain cycle.** If the view controller *also* stores that closure in a property, the view controller holds the closure and the closure holds the view controller. Neither count can ever reach 0, so neither is ever freed. That's a **memory leak**, and it's one of the most common bugs in UIKit codebases.

## The fix: `[weak self]`

```swift
api.fetchTrips { [weak self] result in
    guard let self else { return }
    self.trips = result
    self.tableView.reloadData()
}
```

- `[weak self]` is a **capture list**. It tells the closure not to keep the view controller alive.
- A weak reference doesn't add to the count, so the view controller can be destroyed normally.
- `guard let self else { return }` bails out if the screen has already gone.

## Why does `self` become optional?

A weak reference can't promise the object still exists. If the view controller is destroyed, ARC automatically sets every weak reference to it to `nil`. So inside the closure, `self` has to be an optional (`TripViewController?`), and you unwrap it before use, exactly like any other optional.

## A related gotcha: the main thread

Network callbacks often arrive on a background thread, and UIKit must only be touched on the main thread (same rule as Android). In older code you'll see:

```swift
DispatchQueue.main.async {
    self.tableView.reloadData()
}
```

Newer code marks UI types with `@MainActor` and uses `async/await` to keep this safe.

## Takeaway

When a closure uses `self` and might run later, or be stored, reach for `[weak self]` and `guard let self`. In a mature UIKit codebase, it's one of the first things worth checking when a screen seems to leak memory.
