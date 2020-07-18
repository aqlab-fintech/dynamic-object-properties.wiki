##Memory, Performance and Thread Safety
[ObjectProperty]() instances should be cached by users' application code. Re-creating the same [ObjectProperty]() instances do not have any benefit.

DOP does not impose any restriction for thread-safety. It is thread-safe if the access to the underlying object is thread-safe.

DOP is a generic property descriptor framework. It is more like a different way of managing direct access. There are additional calls on the stack but otherwise the performance impact is minimal (except for [BeanProperty]() - we cover this in the next section).
