### Configuring a class:

To generate a JCR node in a container, you need a name for this node, in this case, the first annotation class should specify what will be the name of the node, in this case the framework allows you to specify a fixed name and a dynamic name.

``@ThunderEntity(name = "**client**") // Fixed name``

or

``@ThunderEntity(propertyName = "**id**") // Dynamic name, which uses the value of the **id** property for the field name.``

***
Note: You can annotate a field to receive the value of the node name: @ Thunderfield (setPropertyName = true)
***

To annotate the field, just use ``@Thunderfield``

``@ThunderEntity(propertyName = "id")``
``public class Client {``

	``@ThunderField``
	``private int id;``

	``@ThunderField``
	``private String name;``

	``@ThunderField``
	``private String email;``

``//get, set ...``
``}``

The output of the code below:

``Session session =... //getSession()``

``Client clt = new Client();``
``clt.setId(1);``
``clt.setName("M. Becker");``
``clt.setEmail("meumundojava@gmail.com");``

``Node root = session.getNode("/content/nodethunder");``
``NodeThunder nt = NodeThunder.create(session, root);``
``nt.save(clt);``

Result in the following structure:

![Image 00](https://raw.github.com/marcusbecker/NodeThunder/master/doc/images/image00.png)

If necessary that the property name of the node is different from the property of the class, the NodeThunder prove the name attribute:

``@ThunderField(name = "code")``
``private Integer codigo;``

To obtain the node name, if it is dynamic, use **setPropertyName** passing **true**:

``@ThunderField(setPropertyName = true)``
``private String nodeKey;``