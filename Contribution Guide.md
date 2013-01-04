Contributors must complete a [Clojure CA](http://clojure.org/contributing).

Those interested in hacking with Typed Clojure should watch the first three screencasts.
They encounter some common problems when hacking Typed Clojure and demonstrate some solutions.

Currently, the main namespace `typed.core` is split over many files, all
loaded by `typed/core.clj`.

The most interesting files include

- `typed/core.clj` 
  - loads most other files
  - definitions of the main user-facing macros and functions
- `typed/check.clj` 
  - the main checking algorithm (`check`)
  - (`typed/check_cljs.clj` for ClojureScript)
- `typed/infer.clj`
  - type variable inference algorithm (`infer`)
- `typed/subtype.clj`
  - subtyping (`subtype`)
- `typed/ann.clj`
  - base annotations on vars and methods
  - base type aliases
- `typed/alter.clj`
  - definitions of parameterised Java classes (like `clojure.lang.Seqable)

