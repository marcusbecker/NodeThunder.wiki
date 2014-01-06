### Configuring a class:

To generate a JCR node in a container, you need a name for this node, in this case, the first annotation class should specify what will be the name of the node, in this case the framework allows you to specify a fixed name and a dynamic name.

_@ThunderEntity(name = "**client**") // Fixed name_

or

_@ThunderEntity(propertyName = "**id**") // Dynamic name, which uses the value of the **id** property for the field name._