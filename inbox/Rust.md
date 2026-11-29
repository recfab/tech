# Rust (Programming Language)

`&str` is called a "string slice"

## String interpolation / formatting

`println!` is a macro that takes a format string and a variable number of arguments.
This is a macro instead of a function so that this can be done in a type-safe way.
Compare this behavior to F# `sprintf` and related functions.
Contrast this behavior with C# `string.Format` and related functions.

Rust has at least 3 markers that can be used in format strings to format the arguments.

- `"{}"` uses the DisplayTrait
- `{:?}`
- `"{:#?}"`

- [[Rust -- Numeric Types]]
