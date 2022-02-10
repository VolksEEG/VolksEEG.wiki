# References

| ID | Title | Link |
|----|-------|--------|
| TRPL | The Rust Programming Language | https://doc.rust-lang.org/book/ |
| PR | Programming Rust, 2nd Edition | https://www.oreilly.com/library/view/programming-rust-2nd/9781492052586/ |

# Notation Obscura

A lot of Rust syntax is easy to interpret for developers used to languages rooted in the C family tree, especially if they are also familiar with Python.
This section highlights some important commonly used notation that may seem obscure.

## Enum Variants

Enums can have variants with data. Match statements can match against the variants, binding variables to the data at the same time.

## `Result` type

___PR p. 13___

For functions that can fail, `Result` is an enum that allows returning either an `Ok(v)` value on success, or an `Err(e)` error value on failure.

## Using `expect` Method To Check A `Result`

___PR p. 13___

This expects that a `Result` contains an `Ok` value and returns it; otherwise it exits the program with an error message.

```rust
   // Given my_function() -> Result, either v will contain the Ok value from
   // my_function, or the program will exit with the message "my_function failed".
   let v = my_function()
              .expect("my_function failed");
```

## Using `unwrap` Method To Check A `Result`

___PR p. 39___

Like `expect`, this unwraps a `Result`, expecting it to contains an `Ok` value and returning it; otherwise it panics, aborting the program (and producing a backtrace if RUST_BACKTRACE=1 is set in the environment).

```rust
   // Given my_function() -> Result, either the program will continue as a
   // result the Ok value from my_function, or the program will panic.
   my_function().unwrap();
```

## Method Chaining

Many functions return an object such that a call may be chained onto the returned value. That may carry through multiple calls. This may be written as a one-liner, or broken up into multiple lines.

Use of expect is one example:

```rust
   let v = my_function()
               .expect("my_function failed");
```

Multiple steps can return a different type (___PR p. 39___). This example is a common pattern, calling something that returns an iterator, and then calling the iterator's `collect()` method to run through it and collect all the iterated items into a vector:

```rust
   // Break up pixels array into chunks of rows, returning an
   // iterator, and collect the iterator's output into a vector.
   let bands: Vec<&mut [u8]> =
       pixels.chunks_mut(rows_per_band * bounds.0).collect();
```

This can be used in a builder pattern (___TRPL sec. 4.2___), where each function returns `self`:

```rust
   // As a one-liner.
   Command::new("/bin/cat").arg("file.txt").spawn();
   
   // Broken into multiple lines.
   Command::new("/bin/cat")
       .arg("file.txt")
       .spawn();
```

## `Option<T>` type

___PR p. 26___

For functions that can return either something or nothing, `Option<T>` is a generic enum that allows returning either`Some(T)` for type T, or  `None`.

## Match Anything Wildcard `_`

___PR p. 29___

In a match, the `_` wildcard pattern matches anything, ignoring the value. Equivalent to the `default:` case in a C/C++ `switch` statement.

## Using A Tuple

___PR p. 28___

Wrap values in parenthesis to use tuples. Can occur in a variety of contexts. This can be fairly subtle to see, because it's easy to think the parenthesis are part of the larger statement syntax and overlook the fact that the expression is using a tuple.

Create a tuple variable. It's very common to omit type declarations whenever possible and rely heavily on the compiler's powerful *type inference* capability, which is based both on the values in the expression, and the use of the variable later in the code flow. This keeps the code very concise.
```rust
    let point = (x, y);
```

Match a tuple of `Results` from string conversions (the parenthesis after the `match` keyword are for creating the tuple, not as part of the match syntax) to a tuple of `Ok` results, returning an `Option` with either `Some` tuple created from the matched results, or `None` in the wildcard case.

```rust
    match (u32::from_str(leftstr), u32::from_string(rightstr)) {
        (Ok(l), Ok(r)) => Some((l, r)),
        _ => None
```

Iterators can enumerate their elements into tuples of `(index, element)` (___PR p. 39___):

```rust
   // The into_iter() iterator gives each iteration of the loop body
   // exclusive ownership of the element; enumerate() pairs up each
   // element with its index.
   for (i, band) in bands.into_iter().enumerate() {
      ...
   }
```

## Generic For All Types Implementing A Trait

___PR p. 28___

In the following, `<T: FromStr>` means a function that works on *any type T that implements the FromStr trait*. It returns a tuple of those types. 

```rust
fn parse_pair<T: FromStr>(s: &str, separator: char) -> Option<(T, T)>
```

Call this with a specific type:
```rust
    parse_pair::<i32>("10,20", ',');
```

## Shorthand Struct Initialization

___PR p. 30___

Long way to initialize a `Complex` containing real and imaginary members `re` and `im` from variables of the same name:

```rust
    let val = Complex { re: re, im: im };
```

Shorthand version since the names are the same:
```rust
    let val = Complex { re, im };
```

## Unit Type

___PR p. 34___

The *unit* type is `()`. It has only one value.

Can be returned when there is no other useful value to return, such as the `Ok` variant of a `Result`.

```rust
fn something() -> Result<(), std::io::Error>
{
    // Do some stuff here that could return an error Result...
    
    Ok(())
}
```

Similar to `void` in C/C++.

## Shorthand `Result` Match Using `?`

___PR p. 34___

The long way to match a `Result` from `File::create() -> Result<std::fs::File, std::io::Error>`:
```rust
let output = match File::create(filename) {
    Ok(f) => f,
    Err(e) => {
        return Err(e);
    }
};
```

Shorthand using the ? operator:
```rust
let output = File::create(filename)?;
```

## Closure Takes Ownership Of Variables

___PR p. 40___

The `move` keyword in front of a closure argument list indicates that it takes ownership of the variables it uses, so that in particular only the closure may use the mutable variables.

```rust
   spawner.spawn(move |_| {
      render(band, band_bounds, band_upper_left, band_lower_right);
   });

```

## Mark Unused Variables With `_`

___PR p. 40___

The compiler assumes that unused functions, arguments, and variables indicate a mistake (perhaps a typo in a name) and warns about them; however, this may be intentional, either because the function signature must conform to an API but an argument isn't needed, or because the code block is in the middle of being developed. Mark these either by replacing (except in the case of a function name) or prefixing the name with `_`.

```rust
   // Not yet using this function, ignore first argument.
   fn _my_unused_function(_: u32, b: u32) -> u32 {
      b / 2
   }
```

This can also be used with closure arguments that are unused:

```rust
   // Ignore the closure argument.
   spawner.spawn(move |_| {
      render(band, band_bounds, band_upper_left, band_lower_right);
   });
```