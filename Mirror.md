In this exercice, we'll have a look at the `Mirror` API and how it can help us inspect objects at runtime. We'll be using it to implement a basic but complete Property List serializer that doesn't use `Codable` and works on any object, without having to conform to any protocols.

⚠️ **You shouldn't have to edit any code in the test bundle - only code in the tested framework.**

## 1️⃣ Basic Types

Open the `PListSerializerTests.swift` test file and un-comment the `testBasicTypes` function. Modify the `PListSerializer` type to pass the test and support serializing all the standard Property List types: `Bool`, `Int`, `Double`, `String`, `Date`, `Data`, `Array`, and `Dictionary`.

For reference, here's an excerpt from the [Property List Wikipedia page](https://en.wikipedia.org/wiki/Property_list):

| Type       | XML element             | Storage format           |
| ---------- | ----------------------- | ------------------------ |
| Bool       | `<true/>` or `<false/>` | No data (tag only)       |
| Int        | `<integer>`             | Decimal string           |
| Double     | `<real>`                | Decimal string           |
| String     | `<string>`              | UTF-8 encoded string     |
| Date       | `<date>`                | [ISO8601 formatted](https://developer.apple.com/documentation/foundation/iso8601dateformatter) string |
| Data       | `<data>`                | [Base64 encoded](https://developer.apple.com/documentation/foundation/nsdata/1413546-base64encodedstring) data      |
| Array      | `<array>`               | Can contain any number of child elements |
| Dictionary | `<dictionary>`          | Alternating <key> tags and plist element tags |

<details><summary>Hints</summary>

The `PListSerializer` type comes with a `write` private helper function to write a line to the stream prefixed with the appropriate amount of indentation.

Notice the keys in the plist are ordered alphabetically.
</details>

## 2️⃣ Arbitrary Types

We can now use the [Mirror](https://developer.apple.com/documentation/swift/mirror) type to support serializing arbitrary types by serializing them as dictionaries. Un-comment the `testArbitraryTypes` function and improve `PListSerializer` to pass the test.

<details><summary>Hints</summary>

All you need is the `init(reflecting:)` initializer and the `children` property.
</details>

## 3️⃣ Enums

Unfortunately, enums don't work as expected 😟. Un-comment and run the `testEnums` function. See how enums mirrors don't contain any children? Fix `PListSerializer` to pass the test and support enums.

<details><summary>Hints</summary>

You'll need the `Mirror.displayType` property and the `String(describing:)` initializer.
</details>

## 4️⃣ Type Comments

By serializing arbitrary values into dictionaries, we've lost precious type information. Wouldn't it be nice if we could keep those in XML comments? Un-comment the `testTypeComments` function and try to make the test pass.

<details><summary>Hints</summary>

`String(describing:)` to the rescue again!
</details>

## 5️⃣ Classes

The current version of the serializer doesn't fully support classes: it only serializes properties from the subclass but not its super classes. Un-comment and try to get the `testClasses` function to pass.

<details><summary>Hints</summary>

You've probably noticed the `Mirror.superclassMirror` property. You'll need it to get the test to pass.
</details>

## 6️⃣ Customization

For the final task of this exercise, we want to allow types to customize the way they serialize by conforming to the `CustomReflectable` protocol. Implement a `Uppercased` wrapper with a `CustomReflectable` conformance to get all property keys in UPPERCASE and get the `testCustomization` unit-test to pass.

<details><summary>Hints</summary>

There are other initializers of `Mirror` with many options. Make sure to read the documentation carefully.
</details>