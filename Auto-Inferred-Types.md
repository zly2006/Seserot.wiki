# Tuple

`(obj1, obj2, ...)` will be inferred as `seserot.Tuple<type1, type2, ...>`.

e.g. `(0, "")`'s type is `Tuple<Int, String>`

# List

`[obj1, obj2, ...]` will be inferred as `seserot.List<type1, type2, ...>`.

e.g. `[0, 1]`'s type is `List<Int, String>`, and `[1, ""]`'s type is `List<Object>`.

# Anonymous Type

`{ a : 1 , b : 1}` will be inferred as

```
class <Anonymous> {
    val a: Int
    val b: Int
}
```

