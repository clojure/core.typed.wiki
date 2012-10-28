Small Tasks

E = easy
M = medium
H = hard

* E Clean up/check test suite
  - after dust settles with dissertation work, may be some fishy things
  - commented out tests
  - failing tests
  - big chunks of useless copy-paste copy :)
* E Clean up typed.core
  - Rearrange stray functions into sections.
  - consider splitting into multiple files/namespaces.
* E Annotate more vars in `clojure.core`, and core Clojure namespaces.
* E Test that all types of destructuring works
* E Encode which types are safe to coerse to a primitive type, and vice-versa
* M Give a decent error message when a polymorphic function cannot be inferred
  - Typed Racket's approach here is good.
* E Use custom exceptions for subtyping and inference errors. (Like Typed Racket)
  - Currently just throws an exception
  - There are a few places that need to catch specifically a subtyping exception, and throw other kinds
* M Eliminate `App` type (`TApp` replaces all usages)
* M Make `RClass`'s first class type constructors (like Haskell type constructors)
  - eg. `Seqable` instead of `(TFn [[x :variance :covariant]] (Seqable x))`
* E Devise better syntax for `TFn`'s (type constructors/functions)
* E Better syntax for `fn>` (anonymous functions with inferred ranges)
* E Support `pfn>` (polymorphic anonymous functions)
  - very little to do IIRC, mostly all there.
* M-H Figure out how to merge several `CountRange`'s in an intersection
  - eg. `(I (CountRange 1 5) (CountRange 2 4)) => (CountRange 2 4)`
  - Useful in cases where you know `(seq coll)` and `(<= 4 (count coll))`
* M-H Support metadata
  - *Almost* works, but `with-meta` should update metadata similar to `assoc` updates heterogeneous maps.
  - This means `with-meta` should be a primitive (no higher order usage)
  - The tricky case is where the target of with-meta already has metadata.
     - it's too inaccurate to put new metadata alongside the old one
     - need to "overwrite" all metadata types in the target.
  - Note: might be useful to formalise this first.
  - ie. `(with-meta {} {:a 1}) => (I (IPersistentMap Nothing Nothing) (IMeta '{:a Number}))`
* M Generalise types in appropriate positions (like Typed Racket)
  - eg. `(loop [a 1] ...)`, `a` should be generalised to `AnyInteger` or `Number` instead of the singleton `1`.
* ? How big a job is supporting multimethods?
  - low hanging fruit is hardcoding `isa?`'s behaviour and linking it up with occurrence typing.
  - eg. 
```clojure
(defmulti mm (fn [a b] [(class a) (class b)]))
(defmethod mm [Integer Number]
  [a b]
  ;; occurrence typing should infer that a : Integer, b : Number.
  ...)
```
* E Ensure that annotations given to Java fields and methods are the same or more specific than the actual Java static type
  - Just need to compare actual type with assumed type via subtyping.
* E Should var annotations be metadata?
  - I like having full control over my annotations.
  - I want to know when they change.
  - Maybe put the type in metadata, but only use the the type in the atoms.