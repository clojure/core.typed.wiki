### Missing Annotations

This is a list of currently unannotated vars in the clojure.core namespace.

```clojure
clojure.core/*2
clojure.core/*3
clojure.core/->ArrayChunk
clojure.core/->Vec
clojure.core/->VecNode
clojure.core/->VecSeq
clojure.core/-cache-protocol-fn
clojure.core/-reset-methods
clojure.core/accessor
clojure.core/add-classpath
clojure.core/ancestors
clojure.core/array-map
clojure.core/aset
clojure.core/aset-boolean
clojure.core/aset-byte
clojure.core/aset-char
clojure.core/aset-double
clojure.core/aset-float
clojure.core/aset-int
clojure.core/aset-long
clojure.core/aset-short
clojure.core/assoc!
clojure.core/await
clojure.core/await-for
clojure.core/await1
clojure.core/biginteger
clojure.core/boolean-array
clojure.core/booleans
clojure.core/byte-array
clojure.core/bytes
clojure.core/chars
clojure.core/chunk-next
clojure.core/conj!
clojure.core/counted?
clojure.core/decimal?
clojure.core/denominator
clojure.core/descendants
clojure.core/disj!
clojure.core/dissoc!
clojure.core/distinct?
clojure.core/doubles
clojure.core/empty
clojure.core/ensure
clojure.core/enumeration-seq
clojure.core/eval
clojure.core/ex-data
clojure.core/extends?
clojure.core/file-seq
clojure.core/find-protocol-impl
clojure.core/find-protocol-method
clojure.core/float-array
clojure.core/float?
clojure.core/floats
clojure.core/fn?
clojure.core/frequencies
clojure.core/get-method
clojure.core/group-by
clojure.core/identical?
clojure.core/into-array
clojure.core/ints
clojure.core/iterator-seq
clojure.core/juxt
clojure.core/keep
clojure.core/keep-indexed
clojure.core/line-seq
clojure.core/load-string
clojure.core/loaded-libs
clojure.core/long-array
clojure.core/longs
clojure.core/make-array
clojure.core/mod
clojure.core/not-any?
clojure.core/not-empty
clojure.core/not-every?
clojure.core/ns-aliases
clojure.core/ns-imports
clojure.core/ns-interns
clojure.core/ns-publics
clojure.core/ns-refers
clojure.core/ns-unalias
clojure.core/ns-unmap
clojure.core/nth
clojure.core/numerator
clojure.core/object-array
clojure.core/parents
clojure.core/partition
clojure.core/partition-by
clojure.core/persistent!
clojure.core/pop!
clojure.core/prefers
clojure.core/quot
clojure.core/rand-nth
clojure.core/ratio?
clojure.core/rational?
clojure.core/re-matches
clojure.core/re-pattern
clojure.core/reductions
clojure.core/ref-history-count
clojure.core/ref-max-history
clojure.core/ref-min-history
clojure.core/ref-set
clojure.core/refer
clojure.core/rem
clojure.core/remove-all-methods
clojure.core/remove-method
clojure.core/replace
clojure.core/replicate
clojure.core/resultset-seq
clojure.core/reversible?
clojure.core/rsubseq
clojure.core/satisfies?
clojure.core/seque
clojure.core/sequence
clojure.core/sequential?
clojure.core/shorts
clojure.core/shuffle
clojure.core/slurp
clojure.core/sort-by
clojure.core/sorted-map
clojure.core/sorted-map-by
clojure.core/sorted?
clojure.core/special-symbol?
clojure.core/spit
clojure.core/struct
clojure.core/struct-map
clojure.core/subseq
clojure.core/supers
clojure.core/take-nth
clojure.core/test
clojure.core/to-array
clojure.core/to-array-2d
clojure.core/trampoline
clojure.core/transient
clojure.core/tree-seq
clojure.core/unchecked-add-int
clojure.core/unchecked-byte
clojure.core/unchecked-char
clojure.core/unchecked-double
clojure.core/unchecked-float
clojure.core/unchecked-int
clojure.core/unchecked-long
clojure.core/unchecked-short
clojure.core/unchecked-subtract
clojure.core/unchecked-subtract-int
clojure.core/underive
clojure.core/update-in
clojure.core/use
clojure.core/var-get
clojure.core/var-set
clojure.core/vector-of
clojure.core/with-bindings*
clojure.core/with-redefs-fn
clojure.core/xml-seq
```

This list can be generated using the following (dirty) code:

```clojure
(->> (ns-publics 'clojure.core)
     (filter (fn [[k v]]
               (and (fn? (var-get v))
                    (not (:macro (meta v))))))
     (map first)
     (map #(clojure.lang.Symbol/create "clojure.core" (name %)))
     (filter #(not (or (@clojure.core.typed.var-env/CLJ-VAR-ANNOTATIONS %)
                       (not= (get-method clojure.core.typed.check/invoke-special %)
                             (get-method clojure.core.typed.check/invoke-special nil)))))
     sort
     ; print 1 per line
     #_((fn [a] (doseq [s a] (prn s)))))
```
