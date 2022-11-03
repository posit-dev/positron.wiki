This style guide mainly pertains to the Rust code as used in Amalthea and its associated crates.

## General

The most relevant pieces are in the [.editorconfig](https://github.com/rstudio/positron/blob/main/amalthea/.editorconfig) file:

```
# Space indentation
[*]
indent_style = space
trim_trailing_whitespace = true
indent_size = 4
```

## Robustness

In general, avoid using `.unwrap()` or `.expect()` -- errors should be handled explicitly, or bubbled via the `?` operator.

- Can the error be handled? If so, it should be handled where the error was produced.
- Is the error fatal? If not, it should be logged, and some "fallback" path should be taken.
- If the error is fatal, then log the fatal error and panic.


## Using Enums

- Rust `enum`s and its facilities for pattern matching are your very best friends. Whenever a particular value might represent different "kinds" of values, you should strongly consider using an `enum` as opposed to (say) a `struct` with some kind of tag.
- When matching an `enum` that might gain new variants over time, avoid using `_` catch-all patterns. Otherwise, the existing catch-all pattern will automatically catch new variants that the caller might've wanted to handle explicitly!
- Prefer using `struct` variants over `tuple` variants, especially if the variant accepts multiple arguments of the same type. Otherwise, it can be easier to mix up the arguments, much like a function with the signature `(bool, bool, bool, bool)`.


## Using Results

- If a function can fail (and most can!), it should return a Result type.
- Consider using `Result<Option<_>>` if the absence of a return value might not be considered an error, but errors might occur while attempting to produce the return value.
- If the caller should be responsible for handling errors, you can bubble those errors using the [question mark operator `?`](https://doc.rust-lang.org/reference/expressions/operator-expr.html#the-question-mark-operator).
- If you want to bubble an empty option as an error, you can use `.into_result()?`. See [unwrap.rs](https://github.com/rstudio/positron/blob/main/amalthea/crates/stdext/src/unwrap.rs) for more details. Be careful in how such errors are handled -- for example, will callers want to log these errors?
- If your function can return multiple classes of errors, it should return an [anyhow](https://docs.rs/anyhow/latest/anyhow/) Result type.
- Otherwise, you should define a separate Error enum, and return instances of that Error type when an error occurs. See [error.rs](https://github.com/rstudio/positron/blob/main/amalthea/crates/harp/src/error.rs) for a simple example. (Consider using [thiserror](https://docs.rs/thiserror/latest/thiserror/) when defining such error types.)


In general, it's common to handle errors immediately where they occur in some way -- for example:

```
let result = match might_fail() {
  Ok(value) => value,
  Err(error) => { log_error(error); return }
}
```

A slightly more ergonomic way to handle this is with the `unwrap!()` macro; e.g.

```
let result = unwrap!(might_fail(), Err(error) => {
  log_error(error);
  return;
});
```

This allows the "primary" code path to represent the happy path, and the various branches to represent "error" paths.

## Using Options

- Does the None state represent an error condition? If so, consider converting it to a result with `into_result()`, or (if it's in our code) changing that code to return a Result instead.
- Prefer unwrapping option types with `if let Some(value) = value { ... }`, or with the `unwrap!()` macro.


## Handling Internal / Unused Errors

When writing a function that should return a non-Result type (say, a `bool` marking whether something succeeded or not, where any potential errors aren't relevant to the caller), then you can consider using the following pattern:

```
fn does_thing() -> bool {

  let result = local! {
    let value = maybe()?.fails()?;
    Ok(())
  }

  result.is_ok()
```

This can allow you to more ergonomically handle errors which you otherwise want to ignore.

## When in Rome

When in doubt, try to structure your code similarly to the code around it, even if that code deviates from the style guide. Alternatively, if you feel the deviations from the style guide in that file impact code legibility, you can reformat the existing code as well. (Consider doing that in a separate commit to keep `diff`s clean.)