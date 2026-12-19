# Known issues

This page lists known limitations of the implementation that are understood
but not yet fixed.

## Characters and strings are based on UTF-16 units

### Problem

R7RS defines a character as a Unicode scalar value, i.e. a code point from `0`
to `#x10FFFF` without the surrogates `#xD800` to `#xDFFF`.  A string is a
sequence of such characters.

*scream* uses Java's UTF-16 representation:

* `SchemeCharacter` wraps a Java `char`, which is a 16-bit UTF-16 unit.
* `SchemeString` wraps a `StringBuilder`, i.e. a sequence of UTF-16 units.

Characters above `U+FFFF`, for example `U+1F600` (the grinning face emoji), are
encoded in UTF-16 as a *surrogate pair*, which are two units: a high surrogate
in `D800`-`DBFF` followed by a low surrogate in `DC00`-`DFFF`.  The surrogate
range itself contains no characters.

### Observed behavior

Checked with the emoji `U+1F600`:

| Expression | r7rs | *scream* |
|------------|------|----------|
| `(string-length "😀")` | `1` | `2` |
| `(char->integer (string-ref "😀" 0))` | `#x1F600`, i.e. `128512` | `55357`, the high surrogate `#xD83D` |
| `(char->integer #\😀)` | `#x1F600` | `55357`, the high surrogate `#xD83D` |
| `#\x1F600` | the character | scan error: the scanner accepts only values up to `#xFFFF` |
| `"\x1F600;"` | a one-character string | a string of two units, which are the correct surrogate pair |

Strings containing characters above `U+FFFF` can be read and written, because the
pairs are kept together in the Java string.  Everything that counts, indexes,
splits or iterates characters sees two characters instead of one, and can
produce a lone surrogate.

The scanner does *not* accept lone surrogates as hex escapes: `#\xD800`,
`"\xD800;"` and `|\xD800;|` are scan errors.

### The bigger change

To be compliant, characters and strings must be based on code points.

* **`SchemeCharacter`:** store an `int` code point instead of a `char`.
  * `createObject( char )` and the flyweight cache need an `int` variant.  The
    cache for the low code points can stay.
  * `toJava()` currently maps to `java.lang.Character`, which cannot hold a
    code point above `U+FFFF`.  A new mapping is needed, for example
    `Integer`, which also affects the Java binding conversions.
* **`SchemeString`:** decide on a representation:
  * Keep the `StringBuilder` and index by code point.  This is simple, but
    `string-ref`, `string-set!` and `substring` become linear in the string
    length.
  * Store an `int[]` of code points.  Indexing is constant, but conversion from
    and to Java strings is needed at all the boundaries.
* **Operations in the string library** that count or index characters, for
  example: `string-length`, `string-ref`, `string-set!`, `string-fill!`,
  `make-string`, `substring`, `string-copy`, `string->list`, `list->string`
  and the ranges of `string->utf8`.
* **Character operations:** `char->integer`, `integer->char`, the case
  operations, `char-numeric?`, `digit-value` and the other predicates, which
  must use the `Character` code point methods.
* **Ports:** `read-char`, `peek-char`, `read-string`, `read-line`,
  `write-char` and `write-string` read and write by character.  The textual
  ports must combine and split surrogate pairs.
* **Scanner:**
  * the `#\x<hex>` rule must accept values up to `#x10FFFF`,
  * the `#\<char>` rule must take a whole code point.
* **Writer:** `write` of a character above `U+FFFF` needs a test with a
  surrogate pair.

`SchemeString.scUnescape()` already creates the correct units for hex escapes
above `U+FFFF` using `appendCodePoint()`, and `scEscape()` passes surrogate
pairs through unchanged.  These two do not have to change.

A test class that systematically checks this should be added with the change.
`WriteReadSymmetryTest` already checks that written data can be read back.

## Datum labels in vectors

Circular structures in lists are written with datum labels, e.g.
`#0=(a b . #0#)`.  `ConsToString` implements this.  Vectors have no such
support: the commented-out test in `R7rs_2_4_Datum_labels_Test` contains a
vector with labels.  Writing a vector that contains itself, directly or through
a list, is expected to recurse without end, since the vector's `forWrite()` and
`forDisplay()` have no cycle detection.  This has not been tested.
