### Configuring a class:

To generate a JCR node in a container it must be named, using a fixed name or a dynamic name. The annotation that defines an entity class as the origin of the JCR node should specify what will it be.

``@ThunderEntity(name = "**client**") // Fixed name``

or

``@ThunderEntity(propertyName = "**id**") // Dynamic name, which uses the value of the **id** property for the attribute name.``

***
Note: You can annotate an attribute to receive the value of the node name: @ Thunderfield (setPropertyName = true)
***

To annotate the attribute, just use ``@Thunderfield``

	@ThunderEntity(propertyName = "id")
	public class Client {

	@ThunderField
	private int id;

	@ThunderField
	private String name;

	@ThunderField
	private String email;

	//get, set ...
	}

The output will be:

	Session session =... //getSession()

	Client clt = new Client();
	clt.setId(1);
	clt.setName("M. Becker");
	clt.setEmail("meumundojava@gmail.com");

	Node root = session.getNode("/content/nodethunder");
	NodeThunder nt = NodeThunder.create(session, root);
	nt.save(clt);

Resulting the structure as shown below:

![Image 05](https://raw.github.com/marcusbecker/NodeThunder/master/doc/images/image05.png)

If the property name of the node needs to be different from the property name of the class, NodeThunder provides it:

``@ThunderField(name = "code")``
``private Integer codigo;``

To obtain the dynamic name of a node use **setPropertyName** passing **true**:

``@ThunderField(setPropertyName = true)``
``private String nodeKey;``