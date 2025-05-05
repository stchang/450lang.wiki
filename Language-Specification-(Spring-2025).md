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

When run, `450lang` programs produce `Result`s, many of which are Racket values

- A **`Result`** is one of:
  - (Racket) `Number`
  - (Racket) `String`
  - (Racket) `Boolean`
  - (Racket) `List`
  - NaN
  - FnResult
  - ErrorResult
