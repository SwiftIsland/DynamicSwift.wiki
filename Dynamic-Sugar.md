In this exercise, we'll have a look at two complementary features of Swift at different stages of maturity. `@dynamicMemberLookup` has recently been made available in the Swift 4.2 betas. On the other hand, `@dynamicCallable` has only just been accepted and will therefore probably make its debut in Swift 5. But thankfully, a toolchain (an installable bundle of the Swift compiler and its associated tools) is available to try it out.

We'll be using them to implement sugar around a custom JSON type and as a wrapper around Apple's JavaScript bridge.

⚠️ **As this workshop depends on the `@dynamicCallable` feature, which is not part of Swift 4.2, please make sure to:**

* Download and install [Xcode 10 beta 2](https://developer.apple.com/download/).
* Download and copy this [toolchain](https://ci.swift.org/job/swift-PR-toolchain-osx/40//artifact/branch-master/swift-PR-16980-40-osx.tar.gz) to the `/Library/Developer/Toolchains/` folder.
* Select the toolchain in Xcode 10 under `Preferences > Components > Toolchains`.

![Xcode Toolchains](Xcode-Toolchains.png)

## JSON Sugar 🍭

In this exercise, we'll be writing an API to work with a JSON data-structure. Open the `JSON.swift` file, you'll find the custom `JSON` enum that we'll be improving on.

### 1️⃣ Helpers

To make it easier to work with, let's start by:

* writing conformances to the different `ExpressibleBy*Literal` protocols,
* writing an `Equatable` conformance,
* writing several helper properties.

Open the `JSONTests.swift` test file, uncomment the `testHelpers` test and get it to pass.

<details><summary>Hints</summary>

If you're having trouble, here is what those functions look like for `String`:

```swift
extension JSON {
    var isString: Bool {
        if case .string = self {
            return true
        } else {
            return false
        }
    }

    var string: String? {
        if case .string(let string) = self {
            return string
        } else {
            return nil
        }
    }
}

extension JSON: ExpressibleByStringLiteral {
    public init(stringLiteral value: String) {
        self = .string(value)
    }
}
```
</details>

### 2️⃣ Array Access

Currently, its quite verbose and ugly to access an element inside an array. It can also trap if we index outside the bounds of the array:

```swift
let json: JSON = [true, "Swift", 42]
let answer = json.array?[2]
let outside = json.array?[3] // It's a trap!
```

Our next task is to implement an indexed subscript for array access. We'll also introduce a new case called `undefined` that will be returned if either the json is not an array or on out of bounds accesses. Uncomment the `testArrayAccess` and get the test to pass.

<details><summary>Hints</summary>

To pass, the test requires that the subscript always returns a `JSON` value.
</details>

### 3️⃣ Dynamic Member Lookup

Finally, we can add the cherry on the cake with `@dynamicMemberLookup`. But before rushing forward, take a few minutes to skim through the [Dynamic Member Lookup proposal](https://github.com/apple/swift-evolution/blob/master/proposals/0195-dynamic-member-lookup.md). It's an interesting look into what Swift Evolution proposals look like, with the reasoning and design decisions behind them. Once you feel ready, go ahead and implement the dynamic subscript that will provide sugar over dictionary access and make the `testDynamicMemberLookup` test pass.

<details><summary>Hints</summary>

If you're read the proposal carefully, you'll find the answer 😛 It just needs one small change.
</details>

## JavaScript Bindings ⛓

We're now ready to level up and use `@dynamicMemberLookup` and other APIs to wrap the JavaScript bindings. As preparation for this exercise, it's worth giving the [JavaScriptCore API](https://developer.apple.com/documentation/javascriptcore) a quick read - especially the `JSContext` and `JSValue` sections. Now, open the `JavaScript.swift` file. In there, you'll find a `JavaScript` singleton that wraps the `JSContext` object and a `JSValue` type that wraps `JavaScriptCore`'s own `JSValue`.

### 1️⃣ Helpers

As with the JSON example, our first step should be to write `ExpressibleBy*Literal` conformances and helper properties for `JSValue` to help working with it. Open the `JavaScriptTests.swift` file, uncomment the `testCasting` function and get the tests to pass. You should be getting the hang of it now!

You can't easily write `ExpressibleByArrayLiteral` and `ExpressibleByDictionaryLiteral` conformances for now, so leave that for a future task.

<details><summary>Hints</summary>

For the `ExpressibleBy*Literal` conformances, you'll need to call into `JavaScriptCore`'s `JSValue` initializers. They all require a `JSContext` object which you can get from the `JavaScript` singleton.

For the helper properties, `JSValue.to*` functions always try to convert the JavaScript value to the target type, resulting in some strange results. To protect the more type-safe realm of Swift, you should check that the value is the correct type before trying to return it.
</details>

### 2️⃣ Array Access & Dynamic Member Lookup

As for the JSON example, we should now add an indexed subscript and `@dynamicMemberLookup` implementation. But you'll also need to provide a setter. To test your implementation works, uncomment `testArrayAccessAndDynamicMemberLookup`.

By the way,  you'll need to make both the `JavaScript` and `JSValue` types comply with `@dynamicMemberLookup`: the former to allow us to access global-scoped objects on `JavaScript.context` and the later to access values on JavaScript objects.

<details><summary>Hints</summary>

On `JSContext`, you'll need the `objectForKeyedSubscript(_:)` and `setObject(_:, forKeyedSubscript:)` functions. On `JSValue`, you'll need the `atIndex(_:)`, `setValue(_:, at:), `forProperty(_:)`, and `setValue(_:, forProperty:)` functions.
</details>

### 3️⃣ Dynamic Callable

Start by skimming through the [Dynamic Callable proposal](https://github.com/apple/swift-evolution/blob/master/proposals/0216-dynamic-callable.md) proposal. As you can see, it has a very similar design to `@dynamicMemberLookup` as both were made to work hand in hand.

Your next task is to provide a `@dynamicCallable` implementation for `JSValue`. It will allow us to call into JavaScript with a nice syntax, as can be seen in the `testDynamicCallable` test. The implementation should be throwing and throw an error when the value is not a function.

If you feel very adventurous, you can also use the `JSContext` type to detect if a JavaScript exception occurred during execution of the function and throw it back.

<details><summary>Hints</summary>

Remember that the `JavaScriptCore` API expects its own `JSValue` objects!
</details>

### 4️⃣ Bonus: ExpressibleByArrayLiteral

⚠️ Be warned, this is a difficult and open-ended task. If you know your JavaScript and want to tackle a hard problem, go ahead.

Now that `@dynamicCallable` is implemented and working, it should be much easier to implement the `ExpressibleByArrayLiteral` conformance. Try to implement it by creating a new array (`JSValue`'s array initializer) and calling the JavaScript `push` function on it.

Hmmm, doesn't seem to work 🤔 What's the problem? Is it solvable?

<details><summary>Hints</summary>

You might want to read this: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind.
</details>
