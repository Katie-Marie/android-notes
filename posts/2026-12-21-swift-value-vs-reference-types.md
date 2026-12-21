# Swift for Android developers: value types vs reference types

I'm an Android developer learning iOS, and one of the first things that surprised me in Swift was how differently it treats copying data. In Kotlin, almost everything you work with is a reference. In Swift, a lot of everyday types are **values**. That changes what happens when you assign a variable or pass something into a function.

## The short version

- **Value type:** each variable holds its **own copy** of the data. Assigning it or passing it on makes a copy, so changing one never affects the other.
- **Reference type:** each variable holds a **pointer to one shared object**. Assigning it or passing it on copies the pointer, so both variables see the same changes.

## Seeing it in code

Here's a Kotlin data class:

```kotlin
data class Trip(var name: String)

val a = Trip("Otago")
val b = a
b.name = "Catlins"
println(a.name) // Catlins
```

Both `a` and `b` point to the same object, so changing `b` changes `a`.

Now the same thing in Swift with a `struct`:

```swift
struct Trip {
    var name: String
}

var a = Trip(name: "Otago")
var b = a
b.name = "Catlins"
print(a.name) // Otago
```

`var b = a` made a copy, so `a` is untouched. Change `struct` to `class` and it prints `Catlins`, just like Kotlin.

A Kotlin data class gives you nice extras (`equals`, `toString`, `copy`), but it's still a class, so it's still a reference type. A Swift struct looks similar but behaves like a value.

## Which types are which

| Value types | Reference types |
|---|---|
| `struct`, `enum` | `class` |
| `Int`, `String`, `Array`, `Dictionary` | `UIViewController`, `UIView` |
| SwiftUI views | Closures |

The one that caught me out: **arrays and strings are value types in Swift.**

```swift
var list1 = [1, 2, 3]
var list2 = list1
list2.append(4)
print(list1) // [1, 2, 3]
```

In Kotlin, two variables pointing at the same `MutableList` would both see the `4`.

## `let` behaves differently too

- A `let` **struct** can't be changed at all, including its properties.
- A `let` **class** can still have its `var` properties changed. Only the reference is fixed.

This is a bit like Kotlin's `val`, which fixes the reference but not the object's contents. Swift structs go further.

## When Swift uses each

Swift prefers **structs by default**, for data models and for SwiftUI views. Copies are cheap and predictable, and you never get surprise changes from somewhere else in the app.

**Classes** are used when something needs a shared identity and a lifecycle. `UIViewController` is a good example of why it has to be a class:

- UIKit keeps references to it (navigation stacks, parent and child controllers, delegates). Everyone has to be talking to *the same* screen, not a copy.
- It has a lifecycle (`viewDidLoad`, `viewWillAppear`), so it needs to stay one object over time.
- You subclass it to make your own screens, and structs can't inherit.

## Takeaway

Coming from Kotlin, the habit to unlearn is assuming that assigning a variable shares the object. In Swift, ask first: *is this a struct or a class?* That tells you whether you're holding a copy or a shared reference.
