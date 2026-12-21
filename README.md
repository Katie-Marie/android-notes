# Katie-Marie Enlow - Native Android Development & Hardware Integration

Hi! I'm Katie-Marie Enlow, a native Android developer in New Zealand, working on precision agriculture software. My day-to-day spans Kotlin and Room, alongside the ongoing migration of a long-lived View-Binding codebase to Jetpack Compose. Plus hardware integration: rate controllers, GPS receivers, and serial-connected agricultural equipment talking to the tablet over USB serial and CAN bus.

These are notes on things I've learned shipping production Android in that environment - Compose quirks, the gotchas of mixing Views and Compose in the same app, and the less-talked-about corner of Android dev where the device is wired to real hardware. Notes-to-self, made public in case they're useful to someone else.

More about me at [katie-marie.github.io](https://katie-marie.github.io).

## Posts

### Android framework

- [2026-05-15 - SharedPreferences listeners don't fire when you register them](posts/2026-05-15-shared-prefs-listener.md)
- [2026-05-18 - Why is this `suspend` and that `launch`?](posts/2026-05-18-suspend-vs-launch.md)
- [2026-05-19 - When a property does two unrelated jobs](posts/2026-05-19-two-jobs-one-field.md)

### Bridging legacy code to Jetpack Compose

- [2026-09-24 - Not every screen should move to Compose](posts/2026-09-24-not-every-screen-should-move-to-compose.md)

### Swift for Android developers

- [2026-12-21 - Value types vs reference types](posts/2026-12-21-swift-value-vs-reference-types.md)
- [2026-12-21 - Closures, ARC and `[weak self]`](posts/2026-12-21-swift-closures-and-weak-self.md)
- [2026-12-22 - `async/await` and the main thread](posts/2026-12-22-swift-async-await.md)

### Hardware integration

- [2026-09-23 - `adb tcpip` drops the transport you're about to read from](posts/2026-09-23-adb-tcpip-drops-the-transport.md)
