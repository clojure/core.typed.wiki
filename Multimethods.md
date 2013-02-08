```clojure
;(ann class (Fn [nil -> nil {:id Class}))

(ann my-mm [Any -> Any])
(defmulti my-mm class)

(defmethod my-mm Integer
  [m]
  m)
```
