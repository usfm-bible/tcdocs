# Paratext Modules Syntax — Discussion Document

## Introduction

This version has been updated based on the experience of implementing this specification proposed in the discussion document.

This is the discussion document for the creation of a new modules syntax for Paratext. The thoughts can be quite random as it is a thinking document.

## Proposal

This is a summary description of a module language extension for USFM 3.1.

## Execution Model

The module language is implemented as a flattener: a one-shot process that takes a module file (already parsed into a USX-style `xml.etree` tree, via the `usfmtc` module) and produces plain USX/USFM output, pulling in and splicing content from other files as needed.

* **One shot.** There is no incremental re-evaluation, no live editing loop. A single pass consumes the whole input tree and state lives only for the duration of that pass.  
* **Pre-scan for macros.** `\mdef-s..\mdef-e` blocks are collected into a macro table in a pre-pass, before the main tree walk, so forward references to macros defined later in the file work correctly. To remove the potential for ambiguity, no macro can be defined twice.  
* **Recover from harmless ambiguity; report genuine failures without abandoning the run.** Flattening does not stop at the first problem. Input that is merely unrecognised rather than wrong (a bare `$` that is not a valid reference) is left alone as literal text. A genuine evaluation failure abandons only the one top-level expansion it occurs in, records an error, and lets the tree walk continue to the next expandable thing — so a failed value never becomes input to another computation. Only a structural fault (recursion depth exceeded) ends the run. See *Recursion and Errors* below.  
* **Scope of implementation.** This is being built independently of Paratext itself, and will likely land in PTXprint first. The internal structure of the flattener is described under *Implementation*, at the end.

## Values and Contexts

### One scalar type: String

The language semantics only promise: a variable holds a value; that value may behave as a string, number, boolean, list, or dict, depending on which function you pass it to. How that value is actually represented internally is an implementation detail, not something module authors should ever rely on or work around directly — nobody writing modules should be manually concatenating lists and strings, or reasoning about separator characters. Every list/dict operation goes through a function (`$list`, `$split`, `$join`, `$dict`, `$iget`, `$iset`, …), and that's the only interface module authors ever see.

Given that, we choose the simplest implementation available: exactly one scalar type, `String` (Tcl-style "everything is a string"), where a string can double as an implicit list:

* A plain **scalar** (a number, a bool, ordinary text) is just a string with no separators in it — equivalently, "a list of one item."  
* A **list** is a string containing zero or more `U+001C` (FS) separator characters between items — e.g. `item1` FS `item2` FS `item3`. An empty string is the empty list. A string with no FS is a one-item list. There is no separate "Array" type — a list *is* a string, always.  
* A **dict** is, likewise, just a string: a list (FS-separated, as above) whose items are themselves `key` `U+001E` (RS) `val` pairs — i.e. `key1` RS `val1` FS `key2` RS `val2` FS ... This mirrors a Lisp alist (a list of pairs) rather than one long flat key/val/key/val list, so pair boundaries are self-evident from the RS inside each item rather than merely "every second item."  
* **Numbers** are strings containing only a valid numeric literal.  
* **Booleans** are the strings `"0"` and `"1"` (see `$bool()`).

Whether a string is a "reference" is not a property of the value at all — it is up to whichever function receives the string to decide what it will and won't parse as a reference. `$r`, `$a`, `$s`, `$l`, `$rall`, and `$reftext` are the functions that give a string reference-shaped meaning; storage knows nothing about it.

**Why this over a strongly-typed value model:** a strongly-typed implementation (distinct `Number`/`Boolean`/`Array`/`Dict` value classes, as an earlier revision of this doc explored) is entirely possible, and would remove the leak-into-output failure mode described below by construction. It's a legitimate alternative if the "everything is a string" model turns out to be awkward in practice. But it's a strictly bigger implementation — more types to define, more coercion rules between them, more surface area overall — for a language whose typical use is tiny modules with modest output, where implementation speed and simplicity matter far more than runtime performance or type-safety guarantees. The single-string model is the one we're building first because it's the smaller thing to build; it can be swapped for a typed model later without changing any module-author-facing behaviour, since the function interface is exactly the same either way.

### Strings not Fragments

Real XML/USX tree content (Elements) cannot be represented as a delimited string, and it is tempting to treat "a piece of tree" as a distinct kind of value. We do not. Nothing a module author can hold in a variable, pass to a function, or receive back from one is ever tree structure. The only currency is the string.

In particular:

* USFM markup inside a string — `\v`, `\q`, a footnote — is inert text while it is a value. A `\mlet-s..\mlet-e` block captures its contents as an ordinary string of USFM text, after expanding them (variables and functions expanded, milestones such as `\mfor` executed); it does not capture a parsed sub-tree. A string that happens to contain `\v 1 In the beginning` is, as a value, just that string.  
* **Built-in functions** (the `$...()` table below) always return a plain string. `$e()` in particular expands a string as a single string result; it does not parse USFM structure such as `\v` out of its argument. Its "never returns Elements" guarantee is therefore trivially true: it returns a string even when that string contains USFM markup.  
* **Macro calls** (`$myfn(...)`, invoking something defined via `\mdef-s..\mdef-e`) likewise return a string, even when the macro body contains block-level USFM. The markup rides along in the returned string as inert text.

Structure comes into being at exactly one point — see *The output boundary* below.

### The output boundary

A string becomes tree structure only when it is written to the flattened file. Concretely: when a top-level `$var` or `$fn(...)` has produced a string result, that result has to be stitched back into the document tree in place of the call that produced it. That stitch is the single point at which the string is re-parsed as USFM and its markup becomes real Elements. Everything upstream of it — arguments, intermediate values, `\mlet` captures, `$e()` results — stays string.

There are, then, two ways a string can reach final output: spliced into the general text/tail flow of the tree (where it is re-parsed as USFM), or used as the value of an attribute (where it is not — an attribute value is final text as-is). Both are *output* contexts, as distinct from being passed on to a further list/dict-aware function.

### Leaking a list/dict into output is an error

FS and RS are never legitimate characters in real document output. It is an error if any value still contains one of them at either output boundary: the text/tail splice or an attribute value. This is the same error in both places: it is "you handed a multi-item list where a single item was expected," caught cheaply by a substring check rather than any type-tracking. There is deliberately no prettifying of a stray separator into a comma or space: that would be a guess at intent, and it would make the same underlying mistake an error in one context and quiet output in another. An author who wants a list rendered as text says so with `$join(",", …)` or `$join(" ", …)`.

The list/dict-aware functions are of course exempt, since FS/RS is exactly what they operate on. (Under a strongly-typed implementation this same mistake — passing a list where a string is needed — would be caught as a type error instead; the language-level behaviour, "this is an error," is the same either way, only the mechanism differs.)

### Multilingual values

A variable's value is not a single string but a small map from language tag (a BCP-47 tag, or `"*"`) to string. Most variables only ever hold a `"*"` form and behave exactly like a plain string; the machinery only becomes visible when an author sets language-specific forms.

* Writing with a `lang` qualifier sets *that tag's* form and leaves any other forms of the same variable intact. Successive writes to the same name under different tags accumulate forms rather than overwriting each other: `\mlet|var="title" val="Léxico" lang="es"\*` then `\mlet|var="title" val="Lexicon" lang="en"\*` leaves `title` holding both.  
* Writing without a `lang` qualifier sets the **`"*"`** form. `"*"` is the canonical, language-neutral form. It is deliberately *not* "whatever `$LANG` currently is" — see *`$LANG`* below.  
* Reading resolves the tag *within the variable*, after the scope chain has already chosen which variable (see *Scoping*): an exact match on the requested tag if present, else `"*"`, else the caller's supplied default. When a read supplies no tag, the requested tag is `"*"` — a bare `$title` asks for the canonical form, not for `$LANG`.

## Syntax

Modules follow USFM. But there are some syntactic extensions needed for modules:

* Strings are delimited with `""` or `''` and their contents are not expanded. Use `$e()` if expansion is desired. Notice that the contents of milestone pairs (not attributes) is expanded and that quotes within plain text are just quotes and do not group or protect.  
* A bare (unquoted) word in argument position is a literal string, not a variable read. `$f(a, b)`, `$f("a", b)`, `$f(a, "b")` and `$f("a", "b")` are all equivalent — `a` is just the string `"a"`. Only the `$` sigil reads a variable: `$a` fetches the variable, `a` and `"a"` are the literal text.  
* Without quotes, the parameters to a function are delimited by ,. Quotes are only stripped and protect where they start a new parameters. Thus `$f(a"b")` is identical to `$f('a"b"')`.  
* **Backslashes in quoted arguments are as written.** Module source is USFM, where a backslash starts a marker. To let module authors write regexes and USFM fragments naturally, the module reader protects the contents of quoted arguments of `$` calls, and of `$#` comments, from the USFM parser: `$sub($x, '\d+', '[\g<0>]')` passes the regex `\d+` and the replacement `[\g<0>]`, and `$if($c, '\v 3 ', '')` passes the inert string `\v 3` , which only becomes a verse if it is output (see *The output boundary*). Unquoted, a backslash starts a USFM marker as usual, so `$f(\bd x\bd*)` passes whatever text the USFM parser leaves, and a marker in an argument can break the call apart; quote any argument holding a backslash. Elsewhere, a literal backslash is written `\\` as in any USFM. (The protection doubles those backslashes before the USFM parser sees the file, so any `$name(` is treated as a call for this purpose, including names that turn out not to be functions or macros.)  
* `$$` escapes a `$` from expanding a possible variable or function. Using `\$` would require either a magic bare marker or a USFM parser extension and since people might want `\$fred`, then there is no delimiting of the USFM marker. `$$` seems simpler. `$e("$$fred")` → `"$fred"`: the `$$` is unescaped once, and the result is not expanded again  
* Variables may be expanded as `$var` or `${var}`. The contents of the braces are expanded to give the name, so `${$fn}` reads the variable named by `$fn`, and `${$fn}("param")` calls the function or macro whose name is in `$fn`. A name computed this way that is not a variable, function or macro is an error, whereas a plain `$var` or `${var}` that is not a variable is left as literal text.  
* An array (list) is held internally as a string with items separated by `U+001C` (FS) — see *Values and Contexts*. All access to a list as a string should be done through `$join()` and `$split()`.  
* `.` is not part of a variable name: `$name.` is the variable `name` followed by a full stop, as prose needs. Use `$iget($var, part)` to access part of a list or dict. A dot inside the braced form (`${var.part}`) is reserved for possible future use as sugar for `$iget`, and is not valid now.  
* Since there is only one scalar type, a list or dict expanded into an ordinary text/attribute context is not "reinterpreted" — it is just a string, and if that string still contains FS/RS separators at the point it reaches output, that is an error (see *Leaking a list/dict into output is an error*, under *Values and Contexts*). Unwrap it first with `$join()`/`$iget()` if you want its contents in plain text.

### Where `$` expressions may appear

`$` expressions can occur anywhere in the tree — inside ordinary USFM text runs (`\p Hello $get("name")` is valid), inside milestone attribute values, and inside the attributes that *name* a variable or macro. Naming attributes expand deliberately: it lets a name be computed, so that `\mlet|var="$prefix.field" …\*` or a generated macro name is possible, which is how one builds up nested-dict-style structure. A literal `$` in a name is written `$$`, as anywhere else.

There is one exception: `$` is never expanded inside text that has been pulled in from imported/referenced scripture (i.e. content spliced in via `\mref`) — a literal `$` in Bible text (e.g. a currency amount) is left alone.

Any `$` not recognised as `$$`, a valid variable reference, or a valid function call is treated as literal text and left alone (recover and continue, rather than a hard parse error).

## Scoping

* `\mdef`, `\mfor` locally scope the variables they define in their own initialisation (macro parameters, the `\mfor` loop variable, etc).  
* **Scope chain for reads.** Only a macro call pushes a local variable frame. Blocks (`\mfor`, `\mif`, `\mlet-s`) run in the frame that encloses them: the frame of the macro they are in, or global. Global sits at the base of the chain. A read (`$get`/`$var`) walks the chain innermost-frame-out and stops at the first frame that binds the name at all — it does not keep searching for a better match. Macro invocation is the exception to what the chain contains (see below).  
* **Language resolution happens within the resolved variable, not within the chain.** The frame walk above finds a *variable*; the `lang` qualifier is resolved only afterwards, inside that one variable's tag→string map (exact tag, else `"*"`, else the caller's default) — see *Multilingual values*. The walk does not resume into outer frames looking for a better language match. A consequence worth stating plainly: a local binding of a name (even one holding only a `"*"` form) shadows a global binding of the same name that has an `"es"` form, even when `"es"` was asked for. Frame proximity beats language specificity, always, because the variable is chosen before the language is.  
* **Macros do not close over the caller's locals.** `\mdef` blocks cannot be nested and must be defined at the top level. Correspondingly, when a macro is *invoked*, its new local frame chains only to global — it does not see the frame of the macro it was called from. (At top level, an `\mfor` loop variable is bound in global for the duration of the loop, so a macro called within that loop does see it.) Non-macro blocks (`\mfor`, `\mif`, `\mlet-s`), by contrast, have no frame of their own and run in their lexically enclosing frame, since they are not "calls" in the same sense. The chain is therefore never more than global plus the current macro's frame.

### Assignment and writing to scope

Assignment comes in three spellings that share one write rule and one multilingual behaviour:

* **`\mlet|var="<name>" val="<value>" [lang="<tag>"]\*`** — the milestone spelling; the value is the `val=` attribute. Being a milestone (a structural token, not text), it is legal in the marker gaps where inline text is not — a run of `\mlet` milestones at the head of a document, or between blocks, is the natural place for setup that `$set()` could not grammatically occupy.  
* **`\mlet-s ... \mlet-e`** — the paired block spelling; the value is the multi-line USFM content of the block, expanded (milestones within it executed) and captured as a string — see *Strings not Fragments*. The block runs in the enclosing frame, so writes within it follow the write rule below as if they were outside it. Use it when the value is a chunk of document that will not fit comfortably in a `val=` attribute.

The write rule, common to all three, asks one question: is this name bound in the current macro's frame (its parameters, or a name already written there)?

* **Yes** → the value is written there.  
* **No** (outside any macro, or the name exists only in global, or nowhere at all) → the value is written to global.

Since blocks have no frames of their own and a macro's frame chains only to global, this is ordinary assignment: a write goes to the variable a read would find, unless that is a local of some other macro, which cannot be seen anyway.

A direct consequence: the imperative "running total" idiom accumulates. Given

```
\mfor-s|var="x" list="$xs"\*
  \mlet|var="total", val="$op(+, $total, $x))"\*
\mfor-e\*
```

the loop has no frame of its own, so each write to `total` goes where `total` lives, the enclosing macro's frame or global, and the total is there after the loop.

Because the only things that create inner-frame bindings are macro parameters and this write rule, a global is hard to shadow by accident: it takes an explicit named binding to do it. That is the intended property.

* **Lifetime.** All state (global and local) lives only for the duration of one flattening run.

## Recursion and Errors

Macros (`\mdef`) may call themselves or other macros recursively. A maximum recursion depth is enforced.

Error handling has three tiers, distinguished by how far the failure can be contained:

* **Recoverable non-error.** Input that is unrecognised rather than wrong — a bare `$` that is not a valid variable reference or function call — is left in place as literal text. Nothing is reported; there is nothing wrong.  
* **Localised expansion failure.** A genuine failure in evaluating one top-level expansion — an unresolved reference, a function called with bad arguments, a macro called with too few arguments, a value that leaks FS/RS into output — abandons only that one top-level expansion. That expansion produces an error marker in place of its result, the error is recorded, and the tree walk continues to the next expandable thing. The failed expansion's value is never propagated sideways into another computation, so one local failure cannot snowball through a `$join` or a comparison into unrelated output. Independent expansions elsewhere in the document still run, and the run ends with a list of the real errors.  
* **Structural failure.** A fault that cannot be contained to a single expression — recursion depth exceeded — raises an exception and ends the run.

The distinction between the second and third tiers is the whole point: reporting a localised failure and carrying on gives a partial, mostly useful document plus a diagnosis, without letting a broken value quietly corrupt everything downstream of it.

## Statements and Functions

### Milestone statements

| Milestone Marker | Parameter Attributes | Description & Usage |
| :---- | :---- | :---- |
| `\mlet` / `\mlet-s ... \mlet-e` | `var="<name>" val="<value>" [lang="<tag>"]` (single) · `var="<name>" [lang="<tag>"]` (paired) | Assignment. The self-closing \`\\mlet |
| `\miset` / `\miset-s … \miset-e` | \`var="" index=" | key\>" val="" \[lang=""\]\` (single) · \`var="" index=" |
| `\mdef-s ... \mdef-e` | `name="<name>" args="<arg1,arg2,...>"` | Macro Definition. Must appear at the top level (cannot be nested inside another `\mdef`, `\mfor`, `\mif`, etc). Defines a reusable block with named parameter bindings. A final argname with a `…` suffix accepts all parameters not yet assigned, as a list; because it means "zero or more," it may legitimately bind to the empty list. Invoked via `$name(params)` (or `${$fnvar}(params)` where `$fnvar` holds the macro name); arguments are bound positionally only at the call site. Supplying fewer arguments than there are fixed (non-`…`) parameters is a localised error (see *Recursion and Errors*): the call is abandoned and marked, the run continues. Calling pushes a fresh local frame chained only to global (the caller's local frame, if any, is not visible to the macro body). Recursive calls are allowed, up to an enforced depth limit. Parameter values are not expanded on input. |
| `\mfor-s ... \mfor-e` | `var="<name>" list="<list>" [slice="<slice>"]` | Collection Iteration. Iterates over a list (FS separated). A ref list is not a list: turn it into one with `$rall()`. The loop has no frame of its own: `var` is bound in the enclosing frame for the duration of the loop, and its previous binding (if any) is restored afterwards. Iterating a dict yields a two-item `[key, value]` list per iteration, which the body indexes with `$iget` (see *`\mfor` and `slice`*). The optional `slice` attribute selects or reshapes what is iterated. The list is expanded once before iteration. |
| `\mif-s ... \mif-e` | `cond="<expression>"` | Multi-line Structural Branching. Evaluates condition; supports optional `\melse\*` milestone within the block. The block is part of the parent frame for variable definitions. |
| `\mref` | `ref="<ref_list>" [config="configid"] [lang="<tag>"]` | USFM Insertion. Splices full USFM sub-tree into the document stream (preserves poetry `\q`, footnotes `\f`, etc.). `ref` is the default attribute (`\mref\|JHN 3:16\*`). The scripture is read in `lang` (default `$LANG`) from the module's project, or from the project of a reference's product. What is included is set by the config (default `"default"`): see *mrefconfig attributes*. Its `$` are not expanded. |
| `\mrefconfig` | `name="configid" settings` | Defines the settings of a config for `\mref`. Settings not given take their defaults. The settings are listed under *mrefconfig attributes*. |
| `\minclude` | `name="filename"` | Reads the filename relative to this file and processes it as if it were expanded here, before anything else is done (so its macros can be used anywhere). `name` is the default attribute: \`\\minclude |

Configuring `\mref`:

```
\mrefconfig|name="clean-text" intro="false" chapters="false" verses="true" notes="false" milestones="false" poetry="true"\*

\mrefconfig|name="academic" intro="true" chapters="true" verses="true" notes="true" milestones="true" poetry="true"\*

\mref|ref="JHN 1" config="clean-text"\*
```

The settings are described under *mrefconfig attributes* below.

### `\mfor` and `slice`

`\mfor` iterates a list. A string with no FS is a one-item list, so a ref list such as `"JHN 3:16; ROM 1"` is iterated as a single item; to iterate its references, use `$rall()` to make a list of them. Iterating a dict is the same operation over its items: each iteration binds `var` to a two-item `[key, value]` list — the pair, normalised from `key` RS `val` to a canonical `key` FS `val` list — which the body indexes with `$iget($var, 0)` for the key and `$iget($var, 1)` for the value. (An implementation may, as a shortcut, leave the RS in place rather than rewriting it, and let the indexing operation recognise a lone RS as a one-pair list and index accordingly. The author-facing behaviour is identical.) Because the bound value is a proper list, indexing it is required; using it bare in output would leak a separator, as any list would.

The optional `slice` attribute reshapes the collection before iteration. It is materialised once, up front: the sliced list is computed, and the loop then runs over the result.

* `slice="keys"` / `slice="values"` — dict only. Iterate the keys, or the values, as a flat single-value list. Applied to a non-dict this is a localised error, since a plain list has no keys.  
* `slice="1::2"`, `slice="::2"`, `slice="-1::"`, etc. — Python extended-slice semantics (`start:stop:step`) over the list. Works on any list.

### Inline functions

| Function Primitive | Signature / Parameter Template | Description & Usage |
| :---- | :---- | :---- |
| `$get()` | `$get(var_name, [lang], [default_val])` or `$var_name` or `${var_name}` | Fetches variable value; `$var` acts as direct shorthand. `$get(v_num, *, "0")` or `$v_num`. `lang` is `*` for the canonical form. Resolution finds the variable by the frame walk first, then resolves the language form within that variable (exact `lang`, else `"*"`, else default) — see *Scoping* and *Multilingual values*. A bare read (no `lang`) asks for `"*"`. |
| `$e()` | `$e(string)` | Expands a string as if it were parsed, returning a single scalar string (never Elements — e.g. it will not parse out `\v` markers; any USFM markup in the result stays inert text). Useful when passing complex strings to macros, and the way to force expansion of a quoted literal's contents. `$e("$a(1Jn 1:1-4)")` |
| `$split()` | `$split(source_str, delimiter)` | Splits `source_str` on `delimiter` and rejoins the pieces as a canonical list (`U+001C`/FS separated). `$split($raw_refs, ",")` |
| `$join()` | \`\$join(join\_string, \[list | ref\_list |
| `$list()` | \`\$list(string | list, string |
| `$dict()` | \`\$dict(array, \[array | string\])\` |
| `$iget()` | `$iget(var, index, default)` | Indexes (numeric position for a list, key for a dict) into the variable returning the value or the default. For a dict, looks for the pair whose part before `U+001E` matches `index`. `$x.y` is the same as `$iget($x, "y")` (subject to implementation: see *Syntax*). Lists are 0 based. |
|  |  |  |
| `$strip()` | \`\$strip(string | list |
| `$len()` | `$len(list)` | Returns the number of items in the list or dictionary (key value pairs). |
| `$range()` | `$range([first], last, [[increment]])` | With one parameter, first \= 0, with 2 parameters, the range is first up to but not including last with an increment of 1, with 3 parameters the increment is also set. Returns a list of all the values in the range. |
| `$if()` | `$if(condition, then_value, [else_value])` | Inline conditional logic returning string/value output. `$if($gt($v, 0), "\v $v", "")`. The values are calculated lazily and only when needed, so the condition is calculated and then either the then or else value. |
| `$and()`, `$or()` | `$and(cond1, cond2)` | Boolean logical operators. A condition is a string. False for "", "0", "f", "false", "n", "no", ignoring case and surrounding space; anything else is true. Returns "0" or "1". `$and($gt($v, 0), $lt($v, 10))` |
| `$not()` | `$not(condition)` | Boolean negation. `$not($eq($v, 0))` |
| `$a()` | `$a(reflist, [lang])` | Gives the abbreviated localised form of a reference. `lang` defaults to `$LANG` (see *Reserved features*). |
| `$s()` | `$s(reflist, [lang])` | Gives the short localised form of a reference. `lang` defaults to `$LANG`. |
| `$l()` | `$l(reflist, [lang])` | Gives the long localised form of a reference. `lang` defaults to `$LANG`. |
| `$()` | `$(reflist, [lang])` | Gives the default form of the reference as specified in `$refform` (a, s, l), which defaults to `s`. `$refform` is read in the language, so it may differ by language. `lang` defaults to `$LANG`. |
| `$r()` | `$r(string, [path], [lang])` | Parses `string` as a reference list, interpreting local book names according to `lang` (default `$LANG`), and returns a string — always another reference-shaped or plain string, never a structured result (see *Values and Contexts*). With no `path`, returns the canonical reference list, e.g. `$r("John 3:16")` → `"JHN 3:16"`. A `path` is dot separated parts that dig into it: on the list, a number (0 based, negative from the end), `first` or `last` chooses a range; on a range, `first` or `last` chooses its start or end reference (resolved to a verse, so `$r("JHN 3", last.last)` is `JHN 3:36`); `book`, `chapter` or `verse` gives that part of a reference, or of the end of a range or list, and ends the path. So `$r("JHN 3:16-18; ROM 1", 0.last.verse)` is `18` and `$r(…, last.chapter)` is `1`. It does not introduce a distinct reference type, new `$` syntax, or dot-sugar. |
| `$rall()` | `$rall(ref, [level])` | Returns a list of the references at the given level ("b", "c", "v", \[None\]) within a canonical ref list (use `$r()` first to canonicalise a localised one). `$rall("GEN-LEV", "b")` returns the list `GEN`, `EXO`, `LEV`. `$rall("JHN 1:1-3", "v")` returns `JHN 1:1`, `JHN 1:2`, `JHN 1:3`. A partial book or chapter stays a range: `$rall("JHN 1:50-3:1", "c")` returns `JHN 1:50-51`, `JHN 2`, `JHN 3:1`. A level of None (the default) simply expands a reference list into its component ranges, returning a list. This is how to iterate references with `\mfor`. |
| `$ldml()` | `$ldml(path, [lang])` | Looks up a path in the flattened LDML for the language, giving the text of the element found, e.g. `$ldml(dates/calendars/calendar[@type="gregorian"]/days/dayContext[@type="format"]/dayWidth[@type="wide"]/day[@type="sun"])`. Lang defaults to `$LANG`. Whitespace (outside quotes) is stripped from the path, so it can run over lines. The flattened LDML comes from SIL's LDML server and is kept in the user's cache (e.g. `~/.cache/usfmtc/ldml`) for next time; it is not the project's LDML file. A path that finds nothing is an error. |
| `$sub()` | `$sub(string, regex, replacement)` | Regex based replacement, exactly as Python's `re.sub(regex, replacement, string)`, returning the result. Quote the regex and replacement: they usually contain `(`, `)` and `,`, and quoting keeps their backslashes as written (see *Syntax*). `$sub($x, '\d+', '[\g<0>]')`, `$sub($x, '(b)(\d)', '<\2\1>')` |
| `$match()` | `$match(string, regex)` | Searches `string` for `regex`, as Python's `re.search` (anchor with `^` or `$` as needed). Without groups in the regex, returns `"1"` or `"0"`. With groups, returns a list of the whole match followed by each group, so that item *n* is group *n* (`$iget($m, 1)` is the first group), or the empty list if there is no match, which is false as a condition. A group that took no part in the match is an empty item. Quote the regex (see *Syntax*). `$iget($match($x, '(\w+)=(\w*)'), 2)` |
| `$op()` | `$op(op, val1, val2)` | Calculates the result of op given the values. This allows us to drop a bunch of rare functions. |
| `$reftext()` | `$reftext("JHN 1:1-4")` | Returns just the verse text or element text contents of the reference. The result has no structure and is just plain text. |
| `$bool()` | `$bool(val)` | Explicit normalization to canonical boolean form (`"1"` or `"0"`). It uses the same rule as every condition: `val` yields `"0"` if it is false (`""`, `"0"`, `"f"`, `"false"`, `"n"`, `"no"`, ignoring case and surrounding space), and `"1"` for anything else, so an unrecognised value is true. Kept as its own function (rather than folded into the comparison operators) so the truthiness rule can grow more sophisticated later — e.g. locale/language-specific truthy words — without changing comparison semantics. |

All of the functions above return a single string (never Elements) — see *Values and Contexts*.

### Reserved features

| Reserved feature | Applicable Markers | Description & Behaviour |
| :---- | :---- | :---- |
| `lang` | `\mlet, \mlet-s, \mref`, and `$get` | Language Qualifier. Binds a written form, a block, or a filter profile to a specific BCP-47 language tag. If omitted, the form written or read is `"*"` — the canonical, language-neutral form — not the value of `$LANG`. \`\\mlet |
| `$LANG` | `$LANG` | An ordinary global variable holding a language tag string. It is not magic: general variable resolution never consults it. It matters only by convention — the reference functions (`$r`, `$a`, `$s`, `$l`, `$()`, `$ldml`) read it as their default working language when their own `lang` argument is omitted (if it is unset, the processor's default language is used), itself falling back to `"*"`/canonical. Set it once for a project and those functions localise consistently without threading `lang` through every call. `\p Active locale: $LANG` |
| `$VRS` | `\mref`, `$reftext()` | System Versification Variable. Names the versification of the module (a standard name such as `eng` or `org`, or a `.vrs` file beside the module). The module's references are in it: the reference functions count verses by it, and `\mref` and `$reftext()` translate their references into the versification of the text they read from (only if it differs), then convert what they insert back into it. Defaults to the versification of the project the module is flattened in, else `eng`. |
| `"default"` | `\mref\|config="default"\*` | The config an `\mref` with no `config` uses. It has the default settings unless the module redefines it with `\mrefconfig\|name="default" ...\*`. |
| `{}` | `${}` | This is always the empty string and useful for block space removal adjacent to module milestones. |
| `#` | `$#` | This is not a variable at all, but a single line comment that is ignored for output. Everything following `$#` on the line is simply dumped along with the \$\#. No expansion occurs. |

### mrefconfig attributes

```
\mrefconfig|name="clean-text" intro="false" chapters="false" verses="true" notes="" milestones="" poetry="true"\*
```

| Attribute | Values and default | Description & Behaviour |
| :---- | :---- | :---- |
| name | `name="configid"` ("default") | Configid being defined. The default configid is "default". Settings that are not given take their defaults (not those of an earlier config of the same name). |
| intro | `intro=bool`, (False) | Include Introductions. This includes introductions at the start of a book. |
| headings | `headings=bool\|"none"\|list` (False) | Which section headings (`\s`, `\r`, etc.) to include. `"false"` leaves out the headings at the start of the fragment, before its first verse, and keeps those inside it. `"true"` includes all of them. `"none"` leaves out all of them. A space separated list of heading markers (e.g. `"s r"`) includes only those, wherever they are. |
| chapters | `chapters=bool` (True) | Include chapter elements. Whether to include chapter elements if they occur within the range. "JHN 1" has a chapter within its range. |
| verses | `verses=bool` (True) | Include verse elements. Whether to include verse elements within the fragment |
| notes | `notes=list` ("") | Which note types to include. A space separated list of note marker types to include. E.g. `notes="f x"`. `"true"` includes all notes and `"false"` none. |
| autosubverse | `autosubverse=bool` (False) | Treat a verse letter as a paragraph of the verse: 1:13c is the third paragraph of 1:13 (e.g. a line of poetry). Without it, a verse letter takes the whole verse. |
| milestones | `milestones=list` ("") | Which milestones to include. A space separated list of milestone markers to include. E.g. "q-s q-e". `"true"` includes all milestones and `"false"` none. |
| missing | `missing="error"\|"ignore"` ("error") | What a reference to a book, chapter or verse the project does not have gives. `"error"` reports it. `"ignore"` leaves out what is missing: a range starts at the first verse of it that the project has and ends at the last, and a reference with none of its verses there gives nothing. The rest of the reference list is included. |

### Operators

Every operator is applied via `$op(op, val1, val2)` (or chained/reduced across more values, per below) — this is confirmed to be the **only** entry point for arithmetic/comparison; there is no infix syntax anywhere in the grammar, so grouping/precedence is handled entirely by nested calls and `()`, exactly like any other function call.

| Operators | Parameters | Description & Behaviour |
| :---- | :---- | :---- |
| `+ - * / %` | `+, val1, val2, …` | For more than 2 vals we keep applying the op to the result and the next val (a reduce). **`+`**: if every operand is purely numeric, do numeric addition (reduce); if any operand is a non-numeric (lexical) string, the whole operation becomes concatenation. **`- /`**: require all operands to be purely numeric — mathematical subtraction/division; not defined for non-numeric operands (see *Recursion and Errors* — this is a localised evaluation error, not a fatal one). **`*`**: the first operand may be a non-numeric string, in which case the remaining operand(s) must be purely numeric and the result is that string repeated (concatenated with itself) that many times — i.e. "multiply a string by n," e.g. `$op(*, "a", 2)` is `"aa"`. For string operands, if the operand is a list, then the operation happens at list level (concatenation and multiply) |
| `> < = !=` | `=, val1, val2` | Comparison uses natural (alphanumeric) ordering: each operand is split into alternating runs of digits and non-digits; runs are compared component-wise, numeric runs by numeric value and non-numeric runs lexically. This makes plain numeric comparison ("3" \< "10") fall out as a special case (a string that is a single numeric run), while also giving sensible results for mixed strings ("3fred" \< "10fred"). Since booleans are just the strings `"0"`/`"1"` (see *Values and Contexts*), they already compare correctly under this rule with no special-casing needed. There is deliberately no implicit truthiness coercion in `> < = !=` — use `$bool()` (see *Inline functions*) if you want to compare two values by their truthiness. |
| `//` | `//, val1, val2` | Integer division, which begs the question what does `/` produce? It produces the shortest floating point representation of the result, including a simple integer (thus 4/2 is 2 not 2.0 or 2.). |

## Markdown Modules

A module may also be written in Markdown. The output is still USFM: a Markdown module is converted to a USFM module, and that is then flattened exactly as any other module. There is no USFM to Markdown direction.

* **Prose is Markdown.** Ordinary Markdown text is converted to USFM by the Markdown converter (headings, paragraphs, emphasis and so on map to USFM markers; the mapping is the converter's business, not the module language's).  
* **Inline `$` expressions work as in USFM.** `$var`, `${var}`, `$fn(...)`, `$$` and `$#` may appear in Markdown prose. The converter treats each `$` expression (and a `$#` comment, to the end of the line) as an opaque token, in the same way as a code span: it is passed through to the USFM untouched, so Markdown never sees the `*`, `_`, `\` or `[` inside it. `$op(*, $r, 7)` is not emphasis.  
* **Everything else is USFM, in a `usfm` fence.** A fenced code block with the info string `usfm` holds ordinary USFM module code: milestones (`\mlet`, `\mfor-s`, `\mif-s`, `\mref`, …), `\mdef-s..\mdef-e` blocks, and any USFM content. Its contents are copied into the converted USFM as they are, at block level between the surrounding Markdown blocks. Markdown does not parse inside the fence, so whitespace, `*`, `_` and `$$` have their USFM module meanings there. There are no milestone statements in Markdown prose; there is no need for an inline `\mlet`.  
* **Block pairs may span fences.** The start and end of a paired milestone may be in different fences, with Markdown between them. The Markdown in between is the body of the block, exactly as if the whole had been written in USFM:

````
```usfm
\mfor-s|var="r" list="$readings"\*
```

## $s($r)

Read this passage *slowly*.

```usfm
\mref|ref="$r"\*
\mfor-e\*
```
````

* **`\minclude` lives in a fence.** Including a `.usfm` file splices its contents into the fence where the `\minclude` is. Including a `.md` file converts it and brackets it out of the fence: the fence is treated as closed before the include and reopened after it, so the included Markdown lands at block level. This works even inside an open block pair (e.g. within `\mfor-s..\mfor-e`), since block pairs are gathered across paragraphs.  
* **A `.usfm` module may not include a `.md` file.**  
* **A Markdown document that is explaining USFM is not a module.** It is not converted, so a `usfm` fence in it is just displayed code.

## Examples

Here are some examples

### Text \+ Reference

A common need is for the reference to head the text it references. This often ends up with chains of

```
\r $s(JHN 1:1-4)
\mref|JHN 1:1-4\*
\r $s(ROM 3:20-21)
\mref|ROM 3:20-21\*
```

It would be great if we could write a function to do this for us:

```
\mdef-s|name="rt" args="reft"\*
\r $s($reft)
\mref|$reft\*
\mdef-e\*

$rt(JHN 1:1-4)
$rt(ROM 3:20-21)
```

### Scripture Calendar

This is a simple 4 row per month calendar that gives a scripture portion per day, all localised. This is a much more complex module and a typical production implementation would keep the settings and main sections in the user module with all the rest \\mincluded in.

The user level file for this would be:

```
\id MOD Scripture calendar module
$# ---------- Settings ----------
\mlet|var="year" val="2027"\*
\mlet|var="weekstart" val="0"\*          $# 0 = Sunday
\mlet|var="width" val="abbreviated"\*    $# or wide, narrow
\mlet|var="title" val="Scripture Calendar"\*
\mlet|var="title" val="Calendrier biblique" lang="fr"\*

\minclude|calendar_module_fns.txt\*

$# ---------- Main ----------
\mlet|var="jan" val="PSA 23; JHN 3:16-17; ROM 8:28-39; PHP 4:4-13; HEB 11:1"\*
\mt1 $get(title, $LANG)
$monthtable(1, $year, $jan)
```

And then calendar\_module\_fns.txt, which nobody looks at:

```
\id MOD Calendar Module functions
$# ---------- Constants ----------
\mlet|var="mlen" val="$list(31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31)"\*
\mlet|var="sakamoto" val="$list(0, 3, 2, 5, 0, 3, 5, 1, 4, 6, 2, 4)"\*

$# ---------- Localised names, looked up once ----------
\mlet-s|var="dn"\*
    \mfor-s|var="k" list="$list(sun, mon, tue, wed, thu, fri, sat)"\*
        $ldml(dates/calendars/calendar[@type="gregorian"]/days/dayContext
[@type="stand-alone"]/dayWidth[@type="$width"]/day[@type="$k"]);
    \mfor-e\*
\mlet-e\*
\mlet|var="daynames" val="$split($sub($dn, ';$', ''), ;)"\*
\mlet-s|var="mn"\*
    \mfor-s|var="m" list="$range(1, 13)"\*
       $ldml(dates/calendars/calendar[@type="gregorian"]/months/monthContext
[@type="stand-alone"]/monthWidth[@type="wide"]/month[@type="$m"]);
    \mfor-e\*
\mlet-e\*
\mlet|var="monthnames" val="$split($sub($mn, ';$', ''), ;)"\*

$# ---------- Cells ----------
$# Day number in bold, a line break, the verse text, then the reference
\mdef-s|name="entry" args="dd, ref"\*
    \bd $dd\bd* // $reftext($ref) \rq $s($ref)\rq*
\mdef-e\*

$# A day beyond the end of the month gives an empty cell; a short reading list cycles
\mdef-s|name="show" args="dd"\*
    \mif-s|cond="$not($op(>, $dd, $cal_ndays))"\*
        $entry($dd, $iget($cal_refs, $op(%, $op(-, $dd, 1), $len($cal_refs))))
    \mif-e\*
\mdef-e\*

$# Positions below 1 hold the overflow days from the end of the month
\mdef-s|name="cell" args="d"\*
    $show($if($op(<, $d, 1), $op(+, $d, 35), $d))
\mdef-e\*

$# ---------- One month: refs is a reference list, expanded to one verse per day ----------
\mdef-s|name="monthtable" args="m, y, refs"\*
    \mlet|var="cal_refs" val="$rall($refs, v)"\*
    \mlet|var="cal_leap" val="$or($and($op(=, $op(%, $y, 4), 0), $op(!=, $op(%, $y, 100), 0)), $op(=, $op(%, $y, 400), 0))"\*
    \mlet|var="cal_ndays" val="$op(+, $iget($mlen, $op(-, $m, 1)), $if($and($op(=, $m, 2), $cal_leap), 1, 0))"\*
    \mlet|var="cal_yy" val="$op(-, $y, $if($op(<, $m, 3), 1, 0))"\*
    $# Weekday of the 1st (0 = Sunday), Sakamoto's method
    \mlet|var="cal_dow" val="$op(%, $op(-, $op(+, $cal_yy, $op(//, $cal_yy, 4), $op(//, $cal_yy, 400), $iget($sakamoto, $op(-, $m, 1)), 1), $op(//, $cal_yy, 100)), 7)"\*
    $# Column of the 1st
    \mlet|var="cal_k" val="$op(%, $op(-, $cal_dow, $weekstart), 7)"\*

    \s $iget($monthnames, $op(-, $m, 1)) $y
    \table-s\*
    \tr
    \mfor-s|var="c" list="$range(1, 8)"\*
        $e('\th$c ')$iget($daynames, $op(%, $op(+, $weekstart, $c, -1), 7))
    \mfor-e\*
    \mfor-s|var="r" list="$range(5)"\*
        \tr
        \mfor-s|var="c" list="$range(1, 8)"\*
            $e('\tc$c ')$cell($op(-, $op(+, $op(*, $r, 7), $c), $cal_k))
        \mfor-e\*
    \mfor-e\*
    \table-e\*
\mdef-e\*
```

## Implementation

This section collects the internal-structure notes; none of it is visible to module authors, and it can change without affecting module behaviour.

Both the inline functions (`$get`, `$join`, `$r`, …) and the milestone/statement handlers (`\mlet`, `\mfor-s/e`, `\mif-s/e`, `\mref`, …) are implemented as methods on a single class (e.g. `Parser`), one method per function/milestone name, rather than as free functions in a registry or as one class per function. Adding a new function or milestone is then a self-contained, additive change: add a method to the class, named/dispatched by the `$name` or marker name it implements.

`\mdef` handling is distinct from the other block milestones: rather than being executed inline during the main tree walk, `\mdef-s..\mdef-e` blocks are collected into a separate macro table during the pre-scan pass, and only evaluated later, at the point a `$fn(...)` call resolves to that macro name.

## Outstanding Issues

These are known and deliberately left for later.

* **`poetry` in `\mrefconfig`.** The examples above use `poetry="true"`, but no `poetry` setting is defined yet, so for now it is an unknown (erroneous) setting. What `poetry="false"` should do (e.g. flatten `\q` lines into a paragraph) is undecided.  
* **Dot sugar (`$x.y`).** On hold: `.` is not part of names and `${var.part}` is reserved, but whether `$x.y` meaning `$iget($x, "y")` is needed, and what else it might do, is undecided.  
* **Product codes.** A reference's product is found by the project's directory name only. The language part (`en+` in `en+BSB+JHN 3:16`) is not yet checked against the project's language; there is no handling of identical projects (the same product in two places); and language tags are not canonicalised (e.g. via langtags.json), so there is no tag fallback.  
* **`getrefs` naming.** Its `headers` option is about headings before a reference (what `\mrefconfig` calls `headings`), while `titles` copies the file headers (`\h`, `\toc`). It may be renamed `headings`, keeping `titles`.  
* **Markdown modules.** Designed (see *Markdown Modules*) but not implemented; they need the Markdown to USFM converter from ptxprint.  
* **ptxprint.** ptxprint is to subclass the usfmtc project classes (`ParatextSettings`, `UsfmCollection`, `Projects`) in place of its own.

