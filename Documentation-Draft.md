Hello ...

# What is combine ...

# Quick start ...

# Inner machinery

Every parser in every language needs roughly these four things to work:
 - The data to parse or a way to obtain that data
 - A definition of the format to parse
 - A way of gathering and returning the information it has found
 - A way to notify about Errors during parsing

`combine` tries to be as generic as possible in these things which results in quite a few trait bounds all over the place.

The following chapters describe the `combine` way of these things and why they are the way they are. This helps a lot understanding error messages and dealing with sticks and stones.

## Input machinery

This is all about the data to parse and how to feed it into the parser. 

For many use cases the full input data is available as `&str` or `&[u8]`. This is like the best food for any parser implementation because the parser can happily jump back to previous positions in the input data and can efficiently match constant subslices with `memcmp` because the input data is laid out in contiguous memory.

`combine` wants to support more constrained environments: Imagine you collect your never ending input into a fixed size ring buffer. Suddenly the parser cannot use `memcmp` anymore because a ring buffers memory is not contiguous. A serial peripheral in a microcontroller can be even more contrained: It delivers its input byte by byte without any type of buffering.

`combine` is also liberal in the type of the input data. It does not have to be a `char` or `u8`. Any type is allowed, as long as it is `Clone` and `PartialEq`.

To classify the abilities of the data source and to allow for more efficient parsing when the data source supports it, `combine` uses a trait hierarchy. You find all these traits under `combine::stream`.

```
   ----------------------------- more capable ------------------------------->

   StreamOnce    Positioned    Resetable    RangeStreamOnce    FullRangeStream
         ^          |              ^          |  |                    |
         |----------┘              └----------┘  |                    |
         └---------------------------------------┘                    |
                                                                      |
   \___________________________________/                              |
                   Stream                                             |
   \______________________________________________________/           |
                        RangeStream                                   |
                             ^                                        |
                             └----------------------------------------┘
```

Every data sources need to implement the base trait `StreamOnce`. Depending on the capabilities of the data source, it may also implement the traits listed right of `StreamOnce`. The traits are ordered; traits to the right require more and more. `Stream` and `RangeStream` are abbreviations and refer to data sources that have all the combined 

 This gives a method to gather one input element at a time. An input element is `char`, `u8` or any self defined type that implements `Clone` and `PartialEq`. No slices of multiple elements, no jumping back to previous input elements.

## Error handling machinery

## Parser

## Output

# Combine parsers

## Matching

## Combining

## Collecting
