# U27001 Scripture Referencing Standard Bug Fixes

M. Hosken

Proposed for the next release of the Scripture Referencing Standard

Corrections to the Scripture Referencing Standard 1.0, added as they are found.

# 1. A book code may not start with two digits

## Problem

`BookCode` allows `digit digit capital` (e.g. `23A`), which is indistinguishable from a verse with a subverse (`PSA 98:1,23a`) when book codes are read case-insensitively. No Appendix 1 code starts with two digits.

## Solution

A digit in a book code must be followed by a capital. In both grammars and the EBNF:

```py
BookCode = capital (capital | digit){2}
  	| digit capital (capital | digit)
```

Book Identifiers prose: "A BookId consists of 3 digits or upper case letters. If the first is a digit, the second must be a letter."

# 2. No way to reference a repeated occurrence of a verse

## Problem

A document such as a flattened module may contain the same verse more than once (e.g. alternative readings `MAT 1:1-25` and `MAT 1:18-25`). A reference cannot say which occurrence it means, so references into such a document (e.g. paragraph adjustment lists) are ambiguous.

## Solution

Add a @occ attribute which may occur alongside @vid or in a verse element. In USFM this changes the \vid milestone from being just at a paragraph level to allow it at the character level too. `\vid|ref="MAT 1:18" occ="2"\*`. This is a change to USFM for 3.1.3.

No solution of how to reference this in SRS yet since `MAT 1:18[2]` is the second paragraph in `MAT 1:18`.

We would need another separator character. The following are options: `\@`, `\&`, `\*`.
