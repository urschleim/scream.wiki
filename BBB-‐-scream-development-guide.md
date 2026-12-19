# General

## Code style

* Maximum line length 80 characters.  Exceptions are possible.
* Prefer column notation of source code.

# First class objects and their textual representation

This page describes how the Java implementation of a first class object (fco)
creates its textual representation, and how this is used by the Scheme
operations `display` and `write`.

## Three representations

`FirstClassObject` offers three operations that create a string:

| Operation | Purpose | Used by |
|-----------|---------|---------|
| `toString()` | Base representation, also used for debugging and in error messages. | Java code, `forWrite()` and `forDisplay()` defaults |
| `forDisplay()` | Human-readable representation. | `(display ...)` |
| `forWrite()` | Machine-readable representation, that can be parsed again by `read` and results in an equal object. | `(write ...)` |

Both `forWrite()` and `forDisplay()` map to `toString()` by default.  A type
overrides them if the human-readable and the machine-readable representations
differ.

`toString()` is *not* the display representation.  `display` and `write` never
call it directly, they use `forDisplay()` and `forWrite()`.  Types like
`SchemeCharacter` have a `toString()` that is only useful for debugging, so
containers must not use it for the elements.

The static operations `FirstClassObject.forDisplay( fco )` and
`FirstClassObject.forWrite( fco )` have to be used from the outside.  They
handle the empty list, which is represented by the Java value `Cons.NIL` and
not by an fco instance, and otherwise call the operations above.

## Examples

| Value | `display` | `write` |
|-------|-----------|---------|
| string `a "b"` | `a "b"` | `"a \"b\""` |
| string with backslash | `a\b` | `"a\\b"` |
| character `#\a` | `a` | `#\a` |
| symbol `donald` | `donald` | `donald` |
| symbol `\|donald duck\|` | `donald duck` | `\|donald duck\|` |
| list `("a" #\b)` | `(a b)` | `("a" #\b)` |
| vector `#("a" #\b)` | `#(a b)` | `#("a" #\b)` |

## Types with their own representations

| Type | `toString()` | `forDisplay()` | `forWrite()` |
|------|--------------|----------------|--------------|
| `SchemeString` | Same as `forWrite()` | The unescaped value | The escaped literal in double quotes |
| `SchemeCharacter` | A debug form like `char:'a'` | The character | The character literal, `#\a`, or `#\space` etc. for the characters that have an r7rs name |
| `Symbol` | The name | The name (default) | The name, or the name in vertical lines if it is not a plain identifier |
| `Cons` | List with elements as by `toString()` | List with elements as by `display` | List with elements as by `write` |
| `Vector` | Vector with elements as by `toString()` | Vector with elements as by `display` | Vector with elements as by `write` |

All other types use the defaults.

## Escaping

### Strings

`SchemeString.scEscape()` creates the content of a string literal from a plain
string.  Escaped are `\\`, `\"` and the control characters `\a \b \t \n \r`.

`SchemeString.scUnescape()` is the inverse and is used when a string literal is
read.  It additionally handles:

* `\|`,
* the hex escape `\x<hex>;`, which must be a Unicode scalar value, i.e. in
  the range `0` to `10FFFF` without the surrogates `D800` to `DFFF`,
* the line continuation: a backslash, optional spaces and tabs, a line ending
  (`\n`, `\r` or `\r\n`) and optional spaces and tabs.  All of this is removed.

### Symbols

A symbol that is not a plain identifier is written in vertical lines, for
example `|donald duck|`.  Inside the lines the rules are different from the
string rules:

* `|` is written as `\|`.
* The control characters use the same mnemonic escapes as strings.
* A backslash is written as `\x5c;`.  The r7rs grammar of symbols has no `\\`.
* A double quote is not escaped.

A name needs the vertical lines if it is not an r7rs identifier, e.g. the empty
name, names with white space or parentheses, names starting with a digit, `.`
and names that would be read as numbers like `+i` or `-inf.0`.

When read, the scanner removes the vertical lines and resolves the escapes, so
`|donald|` and `donald` are the same symbol.

## Lists and vectors

Lists and vectors create their representation by asking each element for its
representation.  `Cons` implements this using `ConsToString`, which is also
responsible for datum labels in circular lists.  `ConsToString` receives the
operation to use for the elements, so the same code generates the `write`, the
`display` and the debug representation.

The empty list, the Java value `Cons.NIL`, is not an fco instance and is handled
by the container.  Both `FirstClassObject.forWrite( Cons.NIL )` and
`FirstClassObject.forDisplay( Cons.NIL )` return `()`.

## Implementing a new type

* Override `toString()` for a useful debug representation.
* If the type has a representation that differs for `display` and `write`,
  override `forDisplay()` and `forWrite()`.  The `forWrite()` result should be
  readable by the scanner and parser.
* If the type is a container, create its representation from the elements'
  `forDisplay()` and `forWrite()` representations, and not from their
  `toString()` representations.
* Do not call `forWrite()` or `forDisplay()` on an element directly if it can be
  the empty list.  Use the static operations on `FirstClassObject`.
