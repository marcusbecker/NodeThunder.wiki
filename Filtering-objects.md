If you are working with a mixed tree, where the node contains different types of objects, to properly use the NodeThunder, you must select the correct type of class. The first way is to let the framework take care of it, the second is to use **mixinTypes**.

Example using **setAutoSetCustomProperty**:

	Node root = session.getNode("/content/nodethunder");
	NodeThunder nt = NodeThunder.create(session, root);

	nt.setAutoSetCustomProperty(true);

	Car car = new Car();
	car.setId(10);
	car.setModel("WV");
	car.setName("Fusk");
	nt.save(car);

	Client clt = new Client();
	clt.setId(1);
	clt.setEmail("meumundojava@gmail.com");
	clt.setName("M. Becker");
	nt.save(clt);

Result:

![Image 03](https://raw.github.com/marcusbecker/NodeThunder/master/doc/images/image03.png)

The framework adds **NodeThunderType** property with the value of the class name to the node. The advantage of this approach is that when trying to populate a client using the node of another type (eg Car), you receive an _IllegalArgumentException_ instead of populated objects wrongly.

To list the objects in a mixed tree, pass true for **filterByNodeType** attribute of the **list** method:

	Node root = session.getNode("/content/nodethunder");
	NodeThunder nt = NodeThunder.create(session);
	List<Client> clt = nt.list(root, Client.class, true);

Using **mixinTypes** requires that the type is already pre-registered in the repository, but it is the recommended approach.

The framework allows you to declare the type using the **propertyType** property of **ThunderEntity** annotation:

	@ThunderEntity(propertyName = "id", propertyType="nthunder:Client")

![Image 02](https://raw.github.com/marcusbecker/NodeThunder/master/doc/images/image02.png)

***
Note: To get the mixins: 	@Thunderfield (setMixinType = true) String [] mixin;
***

Working with **mixinTypes** facilitates the use of JCR queries.
To run a JCR query the NodeThunder provides the method **queryList**:

	NodeThunder nt = NodeThunder.create(session);
	List<Client> clt = nt.queryList(
	"select * from [nthunder:Client] where ISCHILDNODE('/content/nodethunder/')", Client.class);

When working with **mixinTypes** in a mixed tree, objects' filter is done automatically, without generating exceptions conversion.