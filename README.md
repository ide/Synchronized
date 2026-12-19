# Synchronized [![Tests](https://github.com/ide/Synchronized/actions/workflows/tests.yml/badge.svg)](https://github.com/ide/Synchronized/actions/workflows/tests.yml)

Exposes Objective-C's `@synchronized` directive to Swift. Like the Objective-C directive, Synchronized acquires a recursive mutex lock associated with an object, runs a closure, and releases the lock when the closure finishes or throws an Objective-C exception.

## Do you need Synchronized in modern Swift?

In modern Swift, Synchronized is generally not needed. Prefer the platform's native synchronization primitives:

- **`Synchronization.Mutex`** (Swift 6, iOS 18+ / macOS 15+): Use for synchronous mutual exclusion. `Mutex` is a noncopyable value type that binds the lock directly to its protected state with no separate heap allocation and provides Swift 6 concurrency safety.
- **`OSAllocatedUnfairLock`** (`os` framework, iOS 16+ / macOS 13+): Use for synchronous mutual exclusion when supporting earlier OS versions.
- **Swift `actor`s**: Use for asynchronous state isolation.
- **`NSRecursiveLock`**: Use when synchronous re-entrant locking is specifically required.

Synchronized remains relevant only when:

- Swift code must interoperate with existing Objective-C code that locks on the exact same object using `@synchronized(object)`, sharing the Objective-C runtime's recursive monitor table.
- A lock must unwind cleanly when an Objective-C `NSException` is thrown inside the critical section.

## Linking the Framework

Synchronized is available through [CocoaPods](https://cocoapods.org). To install it, add the following line to your Podfile:

```ruby
pod "Synchronized", "~> 4.0"
```

You can also use [Carthage](https://github.com/Carthage/Carthage) to fetch it from GitHub:

```
github "ide/Synchronized" ~> 4.0
```

Once the framework is linked, this Swift code compiles:

```swift
import Foundation
import Synchronized

let x = synchronized(NSObject()) { 0 }
```

## Public API

```swift
public func synchronized(_ object: AnyObject, closure: () -> Void)
```

**Usage:**

```swift
synchronized(mutexObject) {
    // Code to run in your critical section
}
```

---

```swift
public func synchronized<T>(_ object: AnyObject, closure: () -> T) -> T
```

**Usage:**

```swift
let value = synchronized(threadUnsafeDictionary) {
    threadUnsafeDictionary[key]
}
```

## Differences from `@synchronized`

Objective-C's `@synchronized` is a language-level directive and does not introduce a new function scope, so `return` exits the enclosing method:

```objc
- (void)returnDifferenceExample:(id)object
{
    @synchronized(object) {
        return;
    }
    NSLog(@"This line of code does not run.");
}
```

In contrast, `synchronized` takes a closure, which introduces its own function scope. Returning from the closure exits only the closure, not the enclosing function:

```swift
func returnDifferenceExample(_ object: AnyObject) {
    synchronized(object) {
        return
    }
    print("This line of code does run.")
}
```

The closure parameter is non-escaping (backed by `__attribute__((noescape))` in the Objective-C bridge), so code inside `synchronized` can reference instance properties and methods without explicit `self.`, matching Objective-C's `@synchronized` in that regard.
