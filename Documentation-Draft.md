Hello ...

# What is combine ...

# Quick start ...

# Inner machinery

Every parser in every language needs roughly these four things to work:
 - The data to parse or a way to obtain that data
 - A definition of the format to parse
 - A way of gathering and returning the information it has found
 - A way to notify about Errors during parsing

It may also support one or more of these extra functionalities
 - Resume parsing / streaming of input data
 - Giving location information of input data tokens (e.g. line, column for text input)

`combine` tries to be as generic as possible in these things which results in quite a few trait bounds all over the place.

The following chapters describe the `combine` way of these things and why they are the way they are. This helps a lot understanding error messages and dealing with sticks and stones.

## Input machinery

This is all about the data to parse and how to feed it into the parser. 

For many use cases the full input data is available as `&str` or `&[u8]`. This is like the best food for any parser implementation because the parser can happily jump back to previous positions in the input data and can efficiently match constant subslices with `memcmp` because the input data is laid out in contiguous memory.

`combine` wants to support more constrained environments: Imagine you collect your never ending input into a fixed size ring buffer. Suddenly the parser cannot use `memcmp` anymore because a ring buffers memory is not contiguous. Or imagine a serial peripheral in a microcontroller which delivers its input byte by byte without any type of buffering.

`combine` is also liberal in the type of the input data. It does not have to be a `char` or `u8`. Any type is allowed, as long as it is `Clone` and `PartialEq`.

To classify the abilities of the data source and to allow for more efficient parsing when the data source supports it, `combine` uses a trait hierarchy. You find all these traits under `combine::stream`.

```
   ----------------------------- more capable ------------------------------->

   StreamOnce    Positioned    Resetable    RangeStreamOnce    FullRangeStream
         ^          |              ^          |  |                    |
         |----------┘              └----------┘  |                    |
         └---------------------------------------┘                    |    <--- these arrows mean "requires"
                                                                      |
   \___________________________________/                              |
                   Stream                                             |
   \______________________________________________________/           |
                        RangeStream                                   |
                             ^                                        |
                             └----------------------------------------┘
```

Every data source need to implement the base trait `StreamOnce`. Depending on the capabilities of the data source, it may also implement the traits listed right of `StreamOnce`. The traits are ordered; traits to the right require more and more. `Stream` and `RangeStream` are abbreviations and are automatically implemented for data sources that implement all the traits enclosed by the braces `\__/`.

`StreamOnce` provides a method to gather one input element at a time. An input element is `char`, `u8` or any self defined type that implements `Clone` and `PartialEq`. The data source does not need to provide slices of multiple elements, nor jumping back to previous positions in the stream. `StreamOnce` is also the trait that contains the most important associated types for a data source. (The `Range` and `Position` associated types are only meaningful if the data source implements `Positioned` / `RangeStreamOnce`. But because these types depend on the input element type, they are all defined together. If a data source does not implement `RangeStreamOnce`, it simply sets it's `Range` type to its element type.)

For reference, here is the `StreamOnce` definition:

```rust
pub trait StreamOnce {
    type Item: Clone + PartialEq;
    type Range: Clone + PartialEq;
    type Position: Clone + Ord;
    type Error: ParseError<Self::Item, Self::Range, Self::Position>;
    fn uncons(&mut self) -> Result<Self::Item, StreamErrorFor<Self>>;
    fn is_partial(&self) -> bool { ... }
}
```

Next up the hierarchy is `Positioned`. The stream position is mostly opaque to the parser. It is not used to return to some previous position in the input data or to calculate lengths/distances. The parser only ever uses it to order two positions (`StreamOnce::Position : Ord`). Because `Position` has so few constraints, `combine` uses it to track line and column numbers for `&str` input on the fly. Of course this extra work is Opt-In.

```rust
pub trait Positioned: StreamOnce {
    fn position(&self) -> Self::Position;
}
```

Next up is `Resetable`. With a `Resetable` data source, the parser can return to a previously seen position within the stream / look into the future. In context of `Resetable` such a position is called a checkpoint. This is used for combinators like `attempt()` or `choice()`.

Note that the parser doesn't clone the stream, it can only reset the stream to some position it has previously seen. () This trait requires that the data source does some kind of buffering. It does not require the data source to use contiguous memory.

(TODO: How to handle error, if the past is already deleted?).

```rust
pub trait Resetable {
    type Checkpoint: Clone;
    fn checkpoint(&self) -> Self::Checkpoint;
    fn reset(&mut self, checkpoint: Self::Checkpoint);
}
```

With a `RangeStreamOnce` data source, the parser becomes able to do zero copy parsing. The `StreamOnce::Range` type typically is a reference type as well as `Clone + PartialEq` and therefore allows for zero copy comparisions. It is possible to implement a `Range` type for non contiguous memory, but typically this type takes advantage of the continuity of the underlying memory.

`RangeStreamOnce` extends the `Resetable` mechanism by allowing to calculate a distance between checkpoints. The two `usize`s below refer to number of elements. In the case of `&str`, this refers to the number of unicode codepoints, not to the number of bytes.

```rust
pub trait RangeStreamOnce: StreamOnce + Resetable {
    fn uncons_range(&mut self, size: usize) -> Result<Self::Range, StreamErrorFor<Self>>;
    fn uncons_while<F>(&mut self, f: F) -> Result<Self::Range, StreamErrorFor<Self>>
        where F: FnMut(Self::Item) -> bool;
    fn distance(&self, end: &Self::Checkpoint) -> usize;
}
```

Finally, there is `FullRangeStream`. A data source that implements this trait knows how much data it has buffered / how far it can see into the future. It provides access to the total currently available data.

```rust
pub trait FullRangeStream: RangeStream {
    fn range(&self) -> Self::Range;
}
```

### Provided implementations

`combine` supports `&str`, `&[T]`, `Iterator` and `Read` as data source out of the box.

 - `&str` and `&[T]` (if T:Clone) can just be used as input for parsing.
   - If `T` in `&[T]` is not `Clone` or if cloning is expensive, the `SliceStream` wrapper comes to the rescue. Wrapping the input slice in this type makes the `Item` a `&T`.
 - Any `Iterator` can be turned into a data source by wrapping it in `IteratorStream` with `IteratorStream::new(intoiter)`.
 - Any `std::io::Read` byte source can be turned into a data source by wrapping it in `ReadStream` with `ReadStream::new(read)`.

The following table lists the implemented traits and the resulting types for each of the mentioned data sources.

```
pub struct SliceStream<'a, T: 'a>(pub &'a [T]);
pub struct IteratorStream<I>( ... ); // I : Iterator
pub struct ReadStream<R> { ... } // R : Read

|                         | &str               | &[T], T : Clone  | SliceStream<T>    | IteratorStream<I>  | ReadStream<R : Read>   |
|-------------------------|--------------------|------------------|-------------------|--------------------|------------------------|
| trait StreamOnce        | x                  | x                | x                 | x                  | x                      |
|   ↳ type Item           |  char              |  T               |  &T               |   I::Item          |  u8                    |
|   ↳ type Range          |  &str              |  &[T]            |  &[T]             |   I::Item          |  u8                    |
|   ↳ type Position       |  PointerOffset     |  PointerOffset   |  PointerOffset    |   ()               |  usize                 |
|   ↳ type Error          |  StringStreamError |  UnexpectedParse |  UnexpectedParse  |   UnexpectedParse  |  Errors<u8, u8, usize> |
|   ↳ fn is_partial       |  return false      |  return false    |  return false     |   return false     |  return false          |
| trait Positioned        | x                  | x                | x                 |                    |                        |
| trait Resetable         | x                  | x                | x                 | x if I : Clone     |                        |
|   ↳ type Checkpoint     |  &str              |  &[T]            |  &[T]             |                    |                        |
| trait RangeStreamOnce   | x                  | x                | x                 |                    |                        |
| trait FullRangeStream   | x                  | x                | x                 |                    |                        |
| trait DefaultPositioned | x                  | x                | x                 | x                  | x                      |
|   ↳ type Positioner     |  SourcePosition    |  IndexPositioner |  IndexPositioner  |  IndexPositioner   |  IndexPositioner       |
```
`combine` also provides some wrappers which add functionality to less capable stream types or alter their behaviour.

 - `PartialStream`: Wrapping the data source in this type changes the parser behaviour: If the parser hits the end of the input stream and has not found any error yet, it will gracefully ask for more data instead of erroring.
   - As you can see below, not all wrappers propagate the `is_partial()` return value from its wrapped type. That's why you should apply this wrapper last if you chain multiple wrappers.
 - `State`: Wrapping in `State` changes the `Position` type. You can either choose your own `Positioner` by wrapping with `State::with_positioner(s, x)` or using the default positioner by wrapping with `State::new(s)`. You find the used default positioner in the last row in the two tables above and below. 
   - Because position tracking is stateful, the corresponding state (the struct that implements `Positioner`) must be included when creating checkpoints. The `State` wrapper is reused as `Checkpoint` type, but that is only an implementation detail.
   - Note that there are two kinds of default positioners at play here. First, the default positioner of a plain `&str`, ... which is `PointerOffset` (or `usize` for `ReadStream` or `()` for `IteratorStream`). Second the positioner that is applied when using `State::new(s)` which is `SourcePosition` or `IndexPositioner`.
   - `PointerOffset` is most simple but absolutely performant. It does not count anything but is just a raw memory address. If an error type contains position information in `PointerOffet` format, you need to call `translate_position()` on the `PointerOffset`, so that you can make sense of the information.
   - `IndexPositioner` will actively count the number of items from the start of the stream.
   - `SourcePosition` will track the line and column number on the fly by looking out for `\n`. This adds some additional work, but it obviates going through the whole input data again just for making a index based error message / position data human friendly.
 - `BufferedStream`: As you can see in the table above, `IteratorStream` and `ReadStream` don't implement `Positioned` and `Resetable` and therefore not `Stream`. But most of the parser combinators require the input type to be at least a `Stream`. `BufferedStream` helps with that. `BufferedStream` uses a fixed size `VecDeque` to add `Resetable` and `Positioned` to a `StreamOnce` data source. 
   - What happens if the parser wants to reset to a checkpoint that has already been removed from the ring buffer? `BufferedStream` allows to `reset()` to any previous checkpoint, even when it points to deleted data. When the parser calls `uncons()` after it has been reset to a deleted data, `uncons()` returns `Err()` with the static string error message: "Backtracked to far". 
   - When creating the wrapper, you must define the size of the ring buffer / the look ahead ability. The buffer size must fit your parsing problem. Note that `BufferedStream` does not read items from the underlying stream in advance, but only when needed, so the whole buffer size is available for backtracking.
 - `easy::Stream` (Don't confuse that with the trait `Stream`): This Wrapper changes the `Error` type to `easy::ParserError`. The default error type (except for `ReadStream`) is `StringStreamError` or `UnexpectedParse`. These error types are simple enums without any associated data. Therefore these errors types do not track the kind of error or the position of the error in the input data. This is good for no_std environments where allocating is difficult. But when you are interested in more exact details about the parser error and you are fine with allocating all error messages into a `Vec<>`, then just wrap a data source in an `easy::Stream`. See the chapter about the error machinery for more details.


```
pub struct PartialStream<S>(pub S);
pub struct State<I, X> {
    pub input: I,
    pub positioner: X,
}
pub struct BufferedStream<I> where I: StreamOnce + Positioned,  { /* fields omitted */ }
pub struct easy::Stream<S>(pub S);

|                         | PartialStream<S>         | State<S, X : Positioner>         | BufferedStream<S>        | easy::Stream<S>          |
|-------------------------|--------------------------|----------------------------------|--------------------------|--------------------------|
| trait StreamOnce        | x if S : StreamOnce      | x                                | x                        | x if S : StreamOnce      |
|   ↳ type Item           |  S::Item                 |  S::Item                         |  S::Item                 |  S::Item                 |
|   ↳ type Range          |  S::Range                |  S::Range                        |  S::Range                |  S::Range                |
|   ↳ type Position       |  S::Position             |  X::Positon                      |  S::Position             |  S::Position             |
|   ↳ type Error          |  S::Error                |  S::Error                        |  S::Error                |  easy::ParseError<S>     |
|   ↳ fn is_partial       |  return *true*           |  return false                    |  return false            |  S::is_partial           |
| trait Positioned        | x if S : Positioned      | x if S : Positioned              | x                        | x if S : Positioned      |
| trait Resetable         | x if S : Resetable       | x if S : Resetable               | x even if S : !Resetable | x if S : Resetable       |
|   ↳ type Checkpoint     |  S::Checkpoint           |  State<I::Checkp.., X::Checkp..> |  usize                   |  S::Checkpoint           |
| trait RangeStreamOnce   | x if S : RangeStreamOnce | x if S : RangeStreamOnce         |                          | x if S : RangeStreamOnce |
| trait FullRangeStream   | x if S : FullRangeStream | x if S : FullRangeStream         |                          | x if S : FullRangeStream |
| trait DefaultPositioned |                          | x                                |                          |                          |
|   ↳ type Positioner     |                          |  IndexPositioner                 |                          |                          |
```
### Best practices

First you need to answer a few questions about your data source `s`.

 - Is your DataSouce neither a slice nor an `Iterator` nor a `Read`?
    - You could implement `StreamOnce` and siblings, but I recommend implementing `Iterator` or `Read` instead and use the wrappers:
    - `let s = BufferedStream::new(IteratorStream::new(i), 100);` if your source `i` is an `Iterator`.
    - `let s = BufferedStream::new(ReadStream::new(r), 100);` if your source `r` is an `io::Read`.
      - Todo: Why does the `ReadStream` rust doc also wrap with `State`?

 - Do you want nice human readable errors? (and you have `std` available)
    - `let s = easy::Stream(s);` if ` s : &str` or `s : &[T]`.
      - Also use `map(|e| e.translate_position(s))` on all parser errors
    - `let s = easy::Stream(State::new(s));` if `s : &str` and if you are interested in line/column information.
    - `let s = BufferedStream::new(easy::Stream(State::new(IteratorStream::new(i))), 100);` if `i : Iterator`
    - `let s = BufferedStream::new(easy::Stream(State::new(ReadStream::new(r))), 100);` if `r : Read`
      - Todo: Why does the `ReadStream` rust doc also wrap with `State`? Because `easy::Stream` is inside of `BufferedStream`. But why is that so important?

 - Is your data source `s : &[T]` a slice but cloning `T` is too much overhead?
    - Use `SliceStream(s)` instead of `s` (and combine like `easy::Stream(SliceStream(s))`)

 - Is your data arriving in parts?
    - Does waiting for more data and retrying the parsing from the beginning is too much overhead? (> 1kb object size, more than 100 objects per second)
       - Use `PartialStream(s)`. `PartialStream` should be the outermost wrapper. The tradeoff is that the parser output must be 'static. See section TODO for more details.


## Error handling machinery

## Error handling machinery


The default error handling is very simple. Let's look at
a simple example that does not use the `easy` module.

```rust
# use combine::parser::char::char;
# use combine::parser::Parser;
# use combine::error::StringStreamError;

assert_eq!(Err(StringStreamError::UnexpectedParse), char('s').parse("e"));
```

The parser expects an 's' literal, but the input is "e", so the parser returns an error. The exact error is `StringStreamError::UnexpectedParse` and only says that we got a parser error somewhere for an unspecified reason. If we are parsing for example a config file with a syntax error, this information wouldn't help us at all fixing the config file.

`combine` uses this simple error strategy to support `no_std` environments, but its error handling is extensible.
 You can very easily opt in into more precise error messages by using the `easy` machinery.

```
# use combine::parser::char::char;
# use combine::parser::Parser;
# use combine::stream::state::State;
let result = char('s').easy_parse(State::new("e"));

let formatted_err = &format!("{}", result.unwrap_err());

assert_eq!(
"Parse error at line: 1, column: 1
Unexpected `e`
Expected `s`
", formatted_err);
```

The input data is wrapped in `State` to make the position information line and column based. Otherwise the position would simply point to some memory address ("Parse error at 0x55e618410520"), which would not be reproducible within tests.

For `&[T]` input, or if line and column indication don't make sense for your application, you can use `transform_position()` instead of the `State` wrapper to map the memory address based position to an offset. This requires a reference to the input slice. If you don't have that because your data source is `Iterator` based, you can get the same effect by wrapping the input with `State::with_positioner(input, IndexPositioner)`. By the way: `.parse(easy::Stream(input))` is equivalent to .easy_parse(input).

```
# use combine::parser::char::char;
# use combine::parser::Parser;
# use combine::stream::easy;
let input = "e";
let result = char('s').parse(easy::Stream(input)); // same as .easy_parse(input);
let result = result.map_err(|e| e.map_position(|p| p.translate_position(input)));

let formatted_err = &format!("{}", result.unwrap_err());

assert_eq!(
"Parse error at 0
Unexpected `e`
Expected `s`
",
    formatted_err
);
}
```

Its time to look behind the curtain.

As often in the rust world, flexibility is created by using generics, traits and different implementations for different types.

For errors in `combine`, there are two traits: `error::ParseError` and `error::StreamError`.

`combine` implements these traits for the following types, but you could add your own types and implementations as well:

```
impl StreamError for StringStreamError
impl ParseError  for StringStreamError    type StreamError = Self

impl StreamError for UnexpectedParse
impl ParseError  for UnexpectedParse      type StreamError = Self

impl StreamError for easy::Error
impl ParseError  for easy::Error          type StreamError = Self

impl ParseError  for easy::Errors         type StreamError = easy::Error

```

How does the parser know which error type to use? The parser trait has an associated type `Input : Stream`, which
itself has the associated type `Error : ParseError`. Whatever that type is, is used as the actual error type.

You may ask why the error is defined on the input stream. The answer is, that the stream methods
`uncons()`, `uncons_range()` and `uncons_while()` need to be able to return errors, too, and it
saves a lot of type boilerplate when the stream and the parser do not need to be generic over any error.

Note: Since most parsers are generic in terms of their input type (as long as it is a `Stream`),
you can combine any parser with any error stategy and any input. To select an error strategy, you need to create
a wrapper around the actual `input` that reassigns the associated `Error` type. That wrapper only needs to do
some `map_err()` calls in its implementation and that's it. That is what the input wrapper
`easy::Stream` is doing.

Because the parser can access the error type, and the error traits define a few constructor
methods, the parser can create and return new errors when needed. Some constructors take
metadata. It is up to the error type implementation to store or ignore this metadata.

These are the two error traits

```
trait StreamError<Item, Range>: Sized + PartialEq {

    // CONSTRUCTORS

    fn unexpected_token         (token: Item)              -> Self;
    fn unexpected_range         (token: Range)             -> Self;
    fn unexpected_message       (msg:   impl Display)      -> Self
    fn expected_token           (token: Item)              -> Self;
    fn expected_range           (token: Range)             -> Self;
    fn expected_message         (msg:   impl Display)      -> Self;
    fn message_token            (token: Item)              -> Self;
    fn message_range            (token: Range)             -> Self;
    fn message_message          (msg:   impl Display)      -> Self;
    fn unexpected               (info:  Info<Item, Range>) -> Self { ... }
    fn unexpected_static_message(msg:   &'static str)      -> Self { ... }
    fn expected                 (info:  Info<Item, Range>) -> Self { ... }
    fn expected_static_message  (msg:   &'static str)      -> Self { ... }
    fn message_static_message   (msg:   &'static str)      -> Self { ... }
    fn message                  (info:  Info<Item, Range>) -> Self { ... }
    fn end_of_input             ()                         -> Self { ... }
    fn other<E>                 (err:   impl StdError + .) -> Self { ... }

    // COPY into other StreamError

    fn into_other<T>(self) -> T where T: StreamError<Item, Range>;
}


trait ParseError<Item, Range, Position>: Sized + PartialEq {

    type StreamError: StreamError<Item, Range>;

    // CONSTRUCTOR

    fn empty(position: Position) -> Self;
    fn from_error(position: Position, err: Self::StreamError) -> Self;

    // COPY into other StreamError

    fn into_other<T>(self) -> T where T: ParseError<Item, Range, Position>;

    // MODIFICATION

    fn set_position(&mut self, position: Position);
    fn add(&mut self, err: Self::StreamError);
    fn set_expected<F>(self_: &mut Tracked<Self>, info: Self::StreamError, f: F) where F: FnOnce(&mut Tracked<Self>);
    fn merge(self, other: Self) -> Self { ... }
    fn add_expected(&mut self, info: Info<Item, Range>) { ... }
    fn add_unexpected(&mut self, info: Info<Item, Range>) { ... }
    fn add_message(&mut self, info: Info<Item, Range>) { ... }
    fn clear_expected(&mut self) { ... }

    // QUERY

    fn is_unexpected_end_of_input(&self) -> bool;
}
```

So let's first look at all the constructors of the two error traits.

`StreamError` is able to take information about the type of error (expected/unexpected/&str) where
as `ParseError` is `empty()` at first, but allows `StreamError`s to be `add()`ed to it. Also
note that a `ParseError` has an associated type `StreamError`. They come in pairs.

The documentation of `StreamError` states:
"`StreamError` represents a single error returned from a `Stream` or a `Parser`.
Usually multiple instances of `StreamError` are composed into a `ParseError` to build the final error value."


Now let's look at the implementations:

```
pub enum UnexpectedParse {
    Eoi,
    Unexpected,
}
```
`UnexpectedParse` can differentiate between two error sources.


```
pub enum StringStreamError {
    UnexpectedParse,
    Eoi,
    CharacterBoundary,
}
```

## Parser

## Output

# Combine parsers

## Matching

## Combining

## Collecting
