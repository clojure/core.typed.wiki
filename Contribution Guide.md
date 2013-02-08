Contributors must complete a [Clojure CA](http://clojure.org/contributing).

Pull requests cannot currently be merged. Please open a [Jira](http://dev.clojure.org/jira/browse/CTYP)
issue and attach patches there.

Those interested in hacking with core.typed should watch the first three screencasts.
They encounter some common problems when hacking core.typed and demonstrate some solutions.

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

