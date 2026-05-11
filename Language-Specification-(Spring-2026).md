This page contains the `#lang 450lang` [programming language specification](https://en.wikipedia.org/wiki/Programming_language_specification) for Spring 2026.

Much of it is written in terms of Data Definitions, as in lectures and assignments. Some semantics will be described with the syntax when it is easier to do so.

### Syntax

The input syntax is s-expression data and is presented here as such, but the language allows programmers to write code without the leading "quote".

- A **`Program`** is a `List<TopLevelForm>`
  - Represents what the programmer writes, which can be either an `Expression`, or a (variant of) `bind/rec` that associates a variable with an `Expression`. 
- A `TopLevelForm` is either a:
  - `` `(bind/rec ,Var ,Expr)``
    - This top-level `bind/rec` does not have a "body"; instead the introduced variable has global scope analogous to Racket's `define`.
  - ` Expression`
- An **`Expression`** (`Expr`) is one of:
  - ` Atom`, which is one of:
    - `Number`
    - `String`
    - `'TRUE!`
    - `'FALSE!`
    - `mt`
      - Represents the empty list
  - ` Variable` (`Var`), which is a `Symbol`
  - `` `(bind [,Var ,Expr] ,Expr)``
    - defines a variable that is visible in the second `Expr`
  - `` `(bind/rec [,Var ,Expr] ,Expr)``
    - defines a recursive variable that is visible in both the first and second `Expr`s
  - `` `(lm ,List<Var> ,Expr)``
    - a user-defined "lambda" function
  - `` `(iffy ,Expr ,Expr ,Expr)``
    - conditional that follows JS "truthy" (and "falsy") semantics
  - `` `(cond [,Expr ,Expr] ...)``
    - multi-branch conditional that follows JS "truthy" (and "falsy") semantics
    - in each Expr pair, the first Expr is a test to run, and the second is a result to run only if the test comes up true
    - evaluates tests top-to-bottom and stops at the first successful test
    - accepts 'else as the test, and will always run its result if the cond gets to the 'else
  - `` `(∧ ,Expr ...)``
    - short-circuiting logical "and" (so it can't be a function), analogous to Racket's `and`
    - accepts any number of arguments
    - symbol is unicode "wedge", written with `\wedge` + `ctrl-\` in DrRacket
  - `` `(∨ ,Expr ...)``
    - short-circuiting logical "or" (so it can't be a function), analogous to Racket's `or`
    - accepts any number of arguments
    - symbol is unicode "vee", written with `\vee` + `ctrl-\` in DrRacket
  - `` (cons Expr List<Expr)``
    - a function call, where the function may either be a "built-in" Racket function, or a user-defined `lm` "lambda"

The `Expression` data definition is analogous to `Program` in previous assignments, when we did not have "top-level" definitions

### Semantics

`450lang` semantics borrows ideas from many other programming languages. 
- "arithmetic" operations like "plus", "times", and others follows JS coercion semantics (according to `repljs.com`) and the behavior differs depending on the type(s) of the input(s). They may also produce `NaN` with some types of inputs.
- The `iffy` conditional test follows JavaScript "truthy" and "falsy" semantics.
- The `cond` conditional test follows same semantics, as well as racket rules for cond statements.
- The `===` equality operator follows JS "strict" equality
- `lm` behaves like Racket's `lambda`
- `bind` behaves like (a singular version of) Racket's `let`
- `bind/rec` behaves like (a singular version of) Racket's `letrec`

#### Results

When run, `450lang` programs produce `Result`s, many of which are borrowed from Racket.

- A **`Result`** is one of:
  - (Racket) `Number`
  - (Racket) `String`
  - (Racket) `Boolean`
  - (Racket) `List`
  - `NaN`
  - A `FnResult` is one of:
    - Racket function
    - `(lm-result List<Symbol> AST Env)`
  - ErrorResult
    - `(undefined-var-err Var)`
      - An "undefined" error should occur when trying to use an undefined variable.
    - `(not-fn-err Result)`
      - A "not fn" error should occur if attempting to call a non-function.
    - `(arity-err Result List<Result>)`
      - An "arity" error should occur if attempting to call a function with the wrong number of arguments. Note that many functions in the initial environment are "variable arity", which means they accept any number of arguments, and thus should not generate this error. But user-defined `lm` functions must be given the exact number of requirement arguments when called.
    - `(circular-err Var)`
      - A "circular" error occurs when using `bind/rec` incorrectly (e.g., without a base case).
    - `(failed-cond-err)`
      - A "failed cond" error occurs when a cond statement has no true tests.

Note that an environment is a runtime data structure that contains in-scope bindings (though programmers do not have direct access to it). Formally:

- An `Environment` (`Env`) is a `List<(list Var EnvVal)>`
- An `EnvVal` is either:
    - `Result`
    - `Box<Result>`
    - The second case is needed by `bind/rec` to define recursive functions.

#### Initial Environment

A programming language with no "built in" functions, i.e., an empty initial environment, is not very useful.

- As mentioned, `+`, `*`, and other arithmetic primitive operations follow JS coercion semantics. When given lists, `+` appends lists together when all the arguments are lists. Further, when given a mix of lists and strings, the list elements are converted to strings and then "joined" together with commas (test it for yourself in JS!). For other non-number arguments, arithmetic functions follow the JS semantics at `repljs.com` and may produce `NaN`.

In addition to the primitives from previous assignments (`+`, `*`, `===`), here are other primitives in the `INIT-ENV` initial environment (note that the added some most of the following primitives directly correspond to a Racket function and its behavior; unless otherwise indicated, they do not follow JS semantics; when it's not obvious, we indicate the Racket function it’s associated with):
- list functions and constants: `1st`, `2nd`, `3rd`, `4th`, `rst`, `mt` (i.e., "empty"), `cns` (i.e., "cons"), `li` (i.e., "list"), `len` (i.e., "length")
- comparison: `<=`, `<`, `>`, `>=`
- boolean: `¬` (negation)
  - symbol is unicode "neg", written with `\neg` + `ctrl-\` in DrRacket
  - results in true for JS "falsy" values, and false otherwise
- arithmetic: `abs`, `+`, `-`, `*`
- predicates: `cns?`, `li?`, `num?`, `str?`

#### Testing

`450lang` includes some testing forms that are mapped those in `rackunit` and `#lang racket450/testing`, that enable writing tests and examples.

- A `chk=` primitive, mapped to [check-equal?](https://docs.racket-lang.org/rackunit/api.html#%28def._%28%28lib._rackunit%2Fmain..rkt%29._check-equal~3f%29%29) from `rackunit` is available. 
- in addition there's `chk`, which is mapped to `check-true` and `chknot` which is analogous to `check-false`
- The language includes some error predicates to further help with testing
  - `undefined-var-err?`
  - `not-fn-err?`
  - `arity-err?`
  - `circular-err?`
  - `failed-cond-err?`
  - `NaN?`
