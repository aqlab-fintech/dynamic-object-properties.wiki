## Dynamic Object Properties (DOP)
At the presentation layer, it is more flexible to use `Map<String, Object>` instead of well-defined Java Bean classes because of flexibility. But additional memory is required if one chooses to copy from Java Beans. Also there are situations which the specific Java Bean classes are not known in advance (e.g. coding a library). Reflection will be the way (excluding Sun JVM specific [sun.misc.Unsafe]()) but reflection is slow.

Fast bean reflector is a framework for object properties. Here are the available options.
- referring to a Java Bean property ([BeanProperty]())
- providing getter and setter (one of the two or both) ([FunctionalProperty]())
- providing the key to Map<String, Object> instances ([MapBackedProperty]())
- returning `this` as a property ([SelfProperty]())
- forming a chain of properties ([ChainedProperty]())
