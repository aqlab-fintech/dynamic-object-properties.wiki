## Memory, Performance and Thread Safety
[ObjectProperty]() instances should be cached by users' application code. Re-creating the same [ObjectProperty]() instances do not have any benefit.

Regarding thread safety
1. It is developers' responsibility to make sure the object that is backing the property is thread-safe
2. Custom implementation or [FunctionalProperty]() are as safe as the implementation / the functions provided.

Using DOP introduces additional calls on the stack. Other than that the performance is equivalent to compile-time static access.

Creation of certain property types may have overhead at creation. Consult the corresponding API documentation for details.
