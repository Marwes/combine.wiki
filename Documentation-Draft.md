Hello ...

# What is combine ...

# Quick start ...

# Inner machinery

Every parser in every language needs roughly these four things to work:
 - [The data to parse or a way to obtain that data](Input-Machinery)
 - A definition of the format to parse
 - A way of gathering and returning the information it has found
 - [A way to notify about Errors during parsing](Error-Handling)

It may also support one or more of these extra functionalities
 - Resume parsing / streaming of input data
 - Giving location information of input data tokens (e.g. line, column for text input)

`combine` tries to be as generic as possible in these things which results in quite a few trait bounds all over the place.

The following chapters describe the `combine` way of these things and why they are the way they are. This helps a lot understanding error messages and dealing with sticks and stones.


## Parser

## Output

# Combine parsers

## Matching

## Combining

## Collecting
