# Getting Started

core.typed is an optional type system for Clojure. If you are interesting in how core.typed
can help you verify your programs as correct, read on.

# Preliminaries

## "I use Clojure to avoid types!"

Many of us move to Clojure as relief from Java and all its problems.
Java's verbosity, redundant type annotations and "stupid" casts
are often unfairly attributed to shortcomings of static types.

core.typed has a different story to tell:
- type checking is optional
  - only use the type system where you need it
- local type inference is used to infer local bindings
  - locals rarely need type annotations
- it can type check (mostly) normal Clojure code
  - the Clojure you know and love!

If Java has driven you away from types, core.typed could be pleasant surprise.
It might even become one of your go-to tools for code verification in Clojure.

## What are types?

This is a good question, especially in the context of a dynamically-typed (DT) language
where we don't have "types".

We use the term "type" to mean static type and "tag" for runtime tags.
Types only exist at compile time and are used by the static type system to model runtime
invariants and properties.

Thinking of compile-time and runtime as distinct phases in terms of types often helps.
The type system uses types to reason about the runtime behaviour of code, which can
also include tag invariants.

There are no types in Clojure, only tags. We can also say that Clojure has exactly one type: `Any` (subtype of all types).
The closest equivalent to types we have
are ad-hoc comments or doc-strings which describe the input/output behaviour
of functions.

For example, the `number?` predicate returns true if its (runtime) argument
has a tag that is a subtype of `java.lang.Number`, otherwise false. In core.typed
we use a type to model these invariants.
The tag of `number?` might be `IFn`, while its type is `[Any -> boolean :filters {:then (is Number 0) :else (! Number 0)}]`.

In summary:
- types only exist at compile time
- tags only exist at runtime

## Why types?

Why use types at all? A static type checker gives earlier and often clearer type errors.

For example, you might observe:
- fewer "Boolean is not an ISeq" errors without line numbers in production
- more "Cannot pass Boolean to second argument of map" with line numbers at compile time in development.

Types, when coupled with an appropriate doc-string, are excellent machine checkable documentation.
They never go out of date, and are often invaluable as a quick reminder of what a function does.

Types are useful when a program grows, especially when there are multiple contributors.
If a contribution passes the type system, we know that it is type correct (type errors are amongst
the most common user errors in programming).

## Great, types are the answer!

Not quite. Types can help verify that a program is basically correct, but not if it does the right thing.
Use as many verification techniques as you can: core.typed works great coupled with unit testing or
generative testing.

Clojure simply is not built with static typing in mind. It is impractical to expect core.typed alone
to prevent as many user errors as say Haskell's type system: core.typed either needs to choose some
subset of Clojure optimised for user error prevention, or attempt to check all Clojure code
while making some compromises (it does the latter).

This might seem discouraging, but in practice core.typed will catch all type errors in your code.
The problem is some Clojure idioms are so flexible it is often impossible to distinguish
between indended and unintended usage.

A small example: `map` accepts either `nil` or a `Seqable` as a second argument. It is perfectly
valid to provide an argument that is always `nil`, but it's probably not what the user intended.

So for best results, couple core.typed with all the usual testing/verification techniques.

## A few Details

There are some details to keep in mind when using core.typed before you jump in to use it.

### All vars must have annotated static types

   Use `clojure.core.typed/ann` to assign types to vars

   eg. This call gives the var `my-fn` in the current namespace the type `[Any -> Any]` (a function of one argument).

   ```clojure
   (ann my-fn [Any -> Any])
   ```

### Type checking is separate to compilation and must be explicitly run

   Use `clojure.core.typed/check-ns` to type check the current namespace.
   This can be done at the REPL.

### All function arguments need to be annotated, or default to `Any`.

   Use `clojure.core.typed/ann-form` to annotate a function.

   eg.
   ```clojure
   (ann-form #(+ 1 %) [Number -> Number])
   ```

### Everything is type checked, but core.typed can ignore certain expressions

   core.typed is early in development and there are Clojure idioms it cannot
   currently type check. Wrap top-level expressions in `clojure.core.typed/tc-ignore`
   to ignore them.

### `print-env` is your friend

   `clojure.core.typed/print-env` takes a debug string and prints the local type environment at the current expression.

### core.typed understands assertions and conditionals

   Normal "untyped"  Clojure code often use type predicates combined with assertions or conditionals to direct control flow.
   core.typed uses them to gain type information about the current environment.

   ```clojure
   (let [a (ann-form 1 Number)
         _ (print-env "before assert")
         _ (assert (integer? a))
         _ (print-env "after assert")]))

   ; "before assert"{:env {a java.lang.Number}, 
   ;                 :props ()}
   ; "after assert"{:env {_28338 nil, _ nil, a clojure.core.typed/AnyInteger}, 
   ;                :props ((is clojure.core.typed/AnyInteger a) (when (! (U false nil) _) ff) (when (! (U false nil) _) ff) (when (! (U false nil) _28338) ff))}
   ```

   The `:env` map is maps local bindings to their current types.
   `:props` is a list of propositions currently in scope (can usually be ignored, mostly useful for internal debugging purposes).

   Notice the local binding `a` has a more accurate type after the `assert` expression.

   Note: core.typed operates on a hygienic AST, so shadowed bindings will have gensymed names.

### core.typed understands datatype definitions

   Use `clojure.core.typed/ann-datatype` to give a datatype an expected type.

### Use `defprotocol>` instead of `defprotocol`

   core.typed currently cannot understand protocol definitions. Simply replace references to `defprotocol`
   with `clojure.core.typed/defprotocol>`

### core.typed understands simple multimethods
  
   core.typed can infer accurate types for multimethods that dispatch on simple things like keywords or `class`.
   Just assign an expected type to the multimethod's var with `ann` and core.typed will use it to infer accurate
   types in each `defmethod`.

### Types use the current global scope of the namespace

    Simply adding an `(:import ...)` to the `ns` declaration as usual in Clojure brings the class name into scope.
    Otherwise, refers to classes via their fully qualified name.

### Use `cf` to experiment at the REPL

    `clojure.core.typed/cf` takes an expression and optionally an expected type and type checks the expression,
    returning its inferred type.

    eg.
    ```clojure
    clojure.core.typed=> (cf (fn [a]
                               {:pre [(number? a)]}
                               (inc a)))
    [(Fn [Any -> java.lang.Number]) {:then tt, :else ff}]
    ```

    If `cf` returns a vector of results, the first element is the static type.

### Macros & Macro Definitions

    Macro definitions are ignored. The type checker operates on the macroexpanded form from
    the Compiler's analysis phase.


# 

## Functions

