# Usage

## Type Syntax

Rough grammar.

```
Type :=  nil
     |   true
     |   false
     |   (U Type*)
     |   (I Type+)
     |   FunctionIntersection
     |   (Value CONSTANT-VALUE)
     |   (Rec [Symbol] Type)
     |   (All [Symbol+] Type)
     |   (All [Symbol* Symbol ...] Type)
     |   (HMap {Keyword Type*})        ;eg (HMap {:a (Value 1), :b nil})
     |   '{Keyword Type*}              ;eg '{:a (Value 1), :b nil}
     |   (Vector* Type*)
     |   '[Type*]
     |   (Seq* Type*)
     |   (List* Type*)
     |   Symbol  ;class/protocol/free resolvable in context

FunctionIntersection :=  ArityType
                     |   (Fn ArityType+)

ArityType :=   [FixedArgs -> Type]
           |   [FixedArgs RestArgs * -> Type]
           |   [FixedArgs DottedType ... Symbol -> Type]

FixedArgs := Type*
RestArgs := Type
DottedType := Type
```

### Special constants

`nil`, `true` and `false` resolve to the respective singleton types for those values

### Intersections

`(I Type+)` creates an intersection of types.

### Unions

`(U Type*)` creates a union of types.

### Functions

A function type is an ordered intersection of arity types.

There is a vector sugar for functions of one arity.

### Heterogeneous Maps

`(HMap {:a (Value 1)})` is a IPersistentMap type that contains at least an `:a`
key with value `(Value 1)`.

### Heterogeneous Vectors

`(Vector* (Value 1) (Value 2))` is a IPersistentVector of length 2, essentially 
representing the value `[1 2]`.

### Polymorphism

The binding form `All` introduces a number of free variables inside a scope.

Optionally scopes a dotted variable by adding `...` after the last symbol in the binder.

eg. The identity function: `(All [x] [x -> x])`
eg. Introducing dotted variables: `(All [x y ...] [x y ... y -> x])

### Recursive Types

`Rec` introduces a recursive type. It takes a vector of one symbol and a type.
The symbol is scoped to represent the entire type in the type argument.

```clojure
; Type for {:op :if
            :test {:op :var, :var #'A}
            :then {:op :nil}
            :else {:op :false}}
(Rec [x] 
     (U (HMap {:op (Value :if)
               :test x
               :then x
               :else x})
        (HMap {:op (Value :var)
               :var clojure.lang.Var})
        (HMap {:op (Value :nil)})
        (HMap {:op (Value :false)})))))
```

## Anonymous Functions

`typed.core/fn>` defines a typed anonymous function.

```clojure
eg. (fn [a b] (+ a b))
=>
(fn> [[a :- Number]
       [b :- Number]]
   (+ a b))
```

## Annotating vars

`typed.core/ann` annotates vars. Var does not have to exist at usage.

If definition isn't type checked, it is assumed correct anyway for checking usages.

All used vars must be annotated when type checking.

## Annotating datatypes

`typed.core/ann-datatype` annotates datatypes. 

Takes a name and a vector of fieldname/type type entries.

```clojure
(ann-datatype Pair [[lhs :- Term]
                    [rhs :- Term]])

(deftype Pair [lhs rhs]
  ...)
```

## Annotating Protocols

`typed.core/ann-protocol` annotates protocols.

Takes a name and a optionally a :methods keyword argument mapping
method names to expected types.

Protocol definitions should use `typed.core/defprotocol>` (identical syntax to `defprotocol`).

```clojure
(ann-protocol IUnifyWithLVar
              :methods
              {unify-with-lvar [Term LVar ISubstitutions -> (U ISubstitutions Fail)]})

(defprotocol> IUnifyWithLVar
  (unify-with-lvar [v u s]))
```

## Type Aliases

`typed.core/def-alias` defines a type alias.

```clojure
(def-alias Term (I IUnifyTerms 
                   IUnifyWithNil
                   IUnifyWithObject
                   IUnifyWithLVar
                   IUnifyWithSequential
                   IUnifyWithMap
                   IUnifyWithSet
                   IReifyTerm
                   IWalkTerm
                   IOccursCheckTerm
                   IBuildTerm))
```

## Ignoring code

`typed.core/tc-ignore` tells the type checker to ignore any forms in the body.

```clojure
(tc-ignore
(defprotocol IUnifyTerms
  (unify-terms [u v s]))
)
```

## Primitive Java Arrays 

"Typed" arrays can be created with `into-array>`, which has a 2 and 3 arity version.

The correspondence between Typed Clojure types and Java types is subtle here. Usually
`into-array>` accepts a Typed Clojure type as its first argument, followed by a collection (as `clojure.core/into-array`).

```clojure
;; `int` is the primitive int in Java. This creates a primitive array.
(class (into-array> int [1]))
;=> [I

;; This is a Number array with nullable elements.
(class (into-array> (U nil Number) [1]))
;=> [Ljava.lang.Number;

;; This is a Number array with non-nullable elements.
;; Notice this generates the same type as before as Java does not distinguish
;; non-/nullable arrays. Typed Clojure statically disallows nil to be added 
;; as an element from any Clojure it checks.
(class (into-array> Number [1]))
;=> [Ljava.lang.Number;

;; An array of nullable primitive ints does not make sense in Java,
;; so it is generalised to an array of Objects.
(class (into-array> (U nil int) [1]))
;=> [Ljava.lang.Object;

;; Unions are often generalised to Object
(class (into-array> (U clojure.lang.Symbol Number) [1]))
;=> [Ljava.lang.Object;
```

When more control is needed of the Java type, the 3 arity version of `into-array>` accepts
the Java type (in Typed Clojure syntax) as first argument, followed by the Clojure type, and the collection.

```clojure
;; Generalising to Number instead of Object.
(class (into-array> Number (U Integer Number) [1]))
;=> [Ljava.lang.Number;
```

The Clojure element type should be a subtype to the Java element type.

## Declarations

`typed.core/declare-types`, `typed.core/declare-names` and `typed.core/declare-protocols` are similar
to `declare` in that they allow you to use types before they are defined.

```clojure
(declare-datatypes Substitutions)
(declare-protocols LVar)
(declare-names MyAlias)
```

## Checking typed namespaces

`typed.core/check-ns` checks the namespace that its symbol argument represents.

```clojure
(check-ns 'my.ns)
```

## Debugging

`typed.core/print-env` prints the current environment.

```clojure
(let [a 1]
  (print-env "Env:")
  a)
; Prints: "Env:" {:env {a (Value 1)},  ....}
```

`typed.core/cf` (pronounced "check form") can be used at the REPL to return the type of a form.

```clojure
(cf 1)
;=> [(Value 1) {:then [top-filter], :else [bot-filter]} empty-object]
```

## Macros & Macro Definitions

Macro definitions are ignored. The type checker operates on the macroexpanded form from
the Compiler's analysis phase.

