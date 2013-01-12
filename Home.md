# Quickstart

`(typed.core/ann v t)` gives var `v` the static type `t`.

`(typed.core/ann-form f t)` ensures form `f` is of the static type `t`.

`(typed.core/check-ns)` type checks the current namespace.

`(typed.core/cf t)` type checks the form `t`.

# Overview

- [[Rationale]] - Why Typed Clojure exists, what can it do for you?
- [[Screencasts]] - A series of screencasts demonstrating Typed Clojure usage and development
- [[User Documentation]] - Some documentation relevant to end-users
- [[Limitations]] - Known issues

# Contributions

- [[Contribution Guide]] - Some suggestions, requirements, and tips for contributors
- [[Low Hanging Fruit]] - Contributions needed, start here! Try porting untyped code and typing `clojure.core`!
- [[Small Jobs]] - A list of small jobs compiled December 2012, ideal for those wanting to make smaller contributions or get started.

# Design

- [[Multimethods]]
- [[Function types]]
