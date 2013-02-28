# Quickstart

`(clojure.core.typed/ann v t)` gives var `v` the static type `t`.

`(clojure.core.typed/ann-form f t)` ensures form `f` is of the static type `t`.

`(clojure.core.typed/check-ns)` type checks the current namespace.

`(clojure.core.typed/cf t)` type checks the form `t`.

# Getting Started Guide

- [[Introduction and Motivation]]
- [[Annotations]]
- Types
- Functions
- Polymorphism
- Classes
- Interop
- Datatypes and Protocols
- Debugging

# Overview

- [[Rationale]] - Why core.typed exists, what can it do for you?
- [[Quick Guide]] - A refresher for users familiar with core.typed
- [[Screencasts]] - A series of screencasts demonstrating core.typed usage and development. Mostly intended for developers of core.typed.
- [[User Documentation]] - Some documentation relevant to end-users
- [[Limitations]] - Known issues

# Guide

# Contributions

- [[Contribution Guide]] - Some suggestions, requirements, and tips for contributors
- [[Low Hanging Fruit]] - Contributions needed, start here! Try porting untyped code and typing `clojure.core`!
- [[Small Jobs]] - A list of small jobs compiled December 2012, ideal for those wanting to make smaller contributions or get started.

# Design

- [[Multimethods]]
- [[Function types]]
