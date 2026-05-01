# Notes

## Rust Characteristics/Features
- if program passes compiler's checks, it is free of undefined behavior
- **Cargo** is Rust's package manager and build tool (similar to NPM)
    - Cargo can be used to:
        - start a new project
        - build and run program
        - manage any external libraries
- **rustc** is the Rust compiler
- **rustdoc** is the documentation tool
- Cargo can create a new Rust package using:

`$ cargo new hello`

- **Cargo.toml** holds metadata for the package
- When running `cargo run`, Cargo places the executable in the `target` subdirectory at the top of the package
    - Cargo can clean this up using `cargo clean`
- a **crate** is a Rust package, whether a library or an executable, which can be published on **crates.io**

## Rust Functions
- **mut** keyword on parameters allows functions to assign a value to them
- The ! character invokes macros, which is code that is expanded at compile time
    - e.g. `assert!`
- If a function body ends with an expression that is not a semicolon, that is the function's return value
- **trait** is a collection of methods that types can implement
    - e.g. `from_str` -> converting from a str to a designated type (such as u64)
- Rust does **not** have exceptions; all errors are handled using either **Result** or **panic**
- & operator borrows a *reference* to a variable while the * operator *dereferences* it
    - e.g. 
```
let mut d = numbers[0];
    for m in &numbers[1..] {
        d = gcd(d, *m);
}
```

## Unit Tests
- running `cargo test` will automatically gather tests scattered throughout code and run them all
- **attributes** are an open-ended system for marking functions and other declarations with extra information
    - e.g. `#[test]`