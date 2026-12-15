# Swift

Practice exercises from learning the basics of Swift. Each file covers one topic and prints its results, so you can run it and compare the output with the code.

## Topics

| File | What it covers |
| --- | --- |
| [constantsVariablesAndDataTypes.swift](constantsVariablesAndDataTypes.swift) | `let` vs `var`, defining a `struct` with properties and a method, type safety, and type annotations (for example `let number: Double = 3`) |
| [operators.swift](operators.swift) | Arithmetic operators, integer vs. floating-point division, compound assignment (`+=`, `-=`, `*=`, `/=`), and the remainder operator (`%`) |

## Running the examples

You need Swift installed. On macOS it comes with Xcode or the Xcode Command Line Tools (`xcode-select --install`). On other platforms, see [swift.org/install](https://www.swift.org/install/).

Run any file directly from the terminal:

```sh
swift operators.swift
```

You can also paste the code into an Xcode Playground to see each value as it changes.

## Notes

- Some lines are commented out on purpose because they would not compile. For example, `// name = "Elena"` shows that you can't reassign a constant, and `// playerScore = playerName` shows that you can't assign a `String` to an `Int`. Uncomment them to see the compiler error.
- `51 / 4` gives `12` when both values are `Int`, because integer division drops the remainder. With `Double` values it gives `12.75`.
