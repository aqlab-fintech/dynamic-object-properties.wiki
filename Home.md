## Dynamic Object Properties (DOP)
#### Implementations
- referring to a Java Bean property ([BeanProperty](../blob/master/src/main/java/com/aqlab/dynamicobjectproperties/property/BeanProperty.java))
- providing getter and setter (one of the two or both) ([FunctionalProperty](../blob/master/src/main/java/com/aqlab/dynamicobjectproperties/property/FunctionalProperty.java))
- providing the key to Map<String, Object> instances ([MapBackedProperty](../blob/master/src/main/java/com/aqlab/dynamicobjectproperties/property/MapBackedProperty.java))
- returning `this` as a property ([SelfProperty](../blob/master/src/main/java/com/aqlab/dynamicobjectproperties/property/SelfProperty.java))
- forming a chain of properties ([ChainedProperty](../blob/master/src/main/java/com/aqlab/dynamicobjectproperties/property/ChainedProperty.java))
