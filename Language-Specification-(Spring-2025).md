This page contains the `#lang 450lang` [programming language specification](https://en.wikipedia.org/wiki/Programming_language_specification) for Spring 2025.

Much of it is written in terms of Data Definitions. Some semantics will be described with the syntax when it is easier to do so.

### Syntax

- A **`Program`** is a `List<TopLevel>`
  - Represents what the programmer writes, which can be either an Expression, or a version of `bind/rec` that only defines a variable (no body)
- A `TopLevel` is either a:
  - `` `(bind/rec ,Var ,Expr)``
  - ` Expr`
  - Represents code that can only written at the "top-level", i.e., it cannot be nested in other code.
- An **`Expression`** (`Expr`) is one of:
  - ` Atom`, which is one of:
    - `Number`
    - `String`
    - `'TRUE!`
    - `'FALSE!`
  - ` Variable`
  - `` `(bind [,Var ,Expr] ,Expr)``
  - `` `(bind/rec [,Var ,Expr] ,Expr)``
  - `` `(lm ,List<Var> ,Expr)``
  - `` `(iffy ,Expr ,Expr ,Expr)``
  - `` `(∧ ,Expr ...)``
  - `` `(∨ ,Expr ...)``
  - `` (cons Expr List<Expr)``
    - a function call, where the function may either be a "built-in" Racket function, or a user-defined `lm` "lambda"
  - This used to be `Program` in previous assignments (but now `Program` includes "top-level" definitions)

### Semantics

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
    - `UNDEF-ERR`
      - An "undefined" error should occur when trying to use an undefined variable.
    - `NOT-FN-ERR`
      - A "not fn" error should occur if attempting to call a non-function.
    - `ARITY-ERR`
      - An "arity" error should occur if attempting to call a function with the wrong number of arguments. Note that many functions in the initial environment are "variable arity", which means they accept any number of arguments, and thus should not generate this error. But user-defined `lm` functions must be given the exact number of requirement arguments when called.
    - `CIRCULAR-ERR`
      - A "circular" error occurs when using `bind/rec` incorrectly (e.g., without a base case).
