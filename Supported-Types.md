Data classes can contain members with any of the following types:

* All primitives and their wrapped counterparts 
* Any `List`, `Map`, or `Set` of the listed types (you can even nest parameters, e.g.: `List<Set<Integer>>`)
* `CharSequence` and `String`
* Any class that implements `Parcelable` (e.g. other `PaperParcelable` data classes)
* `Bundle` and `PersistableBundle`
* `Size` and `SizeF`
* `SparseArray` of any of the listed types 
* `SparseBooleanArray`
* Arrays of any of the listed types (including multi-dimensional arrays)
* Any `Serializable` type
* Any `Enum` type
* `IBinder` types
* Anything else can be supported via the `TypeAdapter` interface
