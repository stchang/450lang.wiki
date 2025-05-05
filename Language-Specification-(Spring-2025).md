This page contains the `#lang 450lang` specification for Spring 2025.

### Syntax

- A **`Program`** is a `List<TopLevel>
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
    - Represents a function call, where the function may either be a "built-in" Racket function, or a user-defined `lm` "lambda"
  - This used to be `Program` in previous assignments. 