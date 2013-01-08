```clojure
;(ann class (Fn [nil -> nil {:id Class}

(ann-multi [Any -> Any])
(defmulti my-mm class)

(defmethod my-mm Integer
  [m]
  m)
```
