The NodeThunder offers some nice features for working with lists.
The first is the cascade:

``@ThunderField(cascade = true)``
``private List<Object> list;``

By setting cascade to true, all objects in the list will be saved together with the parent object. To populate the list when loading the main object, use:

``@ThunderField(lazy = false)``

### Example:

	@ThunderEntity(propertyName = "id")
	public class Client {

	@ThunderField
	private int id;

	@ThunderField
	private String name;

	@ThunderField
	private String email;

	@ThunderField(cascade = true)
	private List<Address> address;


	//get, set ...
	}


***
Note: For lists, the **name property** is ignored.
***

	@ThunderEntity(name = "address")
	public class Address {

	@ThunderField
	private String name;

	@ThunderField
	private String description;

	//get, set ...

	}

The output of the code below:

	Session session =... //getSession()

	Client clt = new Client();

	clt.setId(1);
	clt.setName("M. Becker");
	clt.setEmail("meumundojava@gmail.com");

	Node root = session.getNode("/content/nodethunder");

	NodeThunder nt = NodeThunder.create(session, root);

	List<Address> lst = new ArrayList<Address>(3);
	lst.add(new Address("First address", "123, São Paulo, SP"));
	lst.add(new Address("Second address", "345, Rio de Janeiro, RJ"));
	lst.add(new Address("Third address", "678, New York, NY"));
	clt.setAddress(lst);


	nt.save(clt);

Result in the following structure:

![Image 00](https://raw.github.com/marcusbecker/NodeThunder/master/doc/images/image00.png)

Replacing _@ThunderEntity ( **name** = "address")_ by _@ThunderEntity ( **propertyName** = "description")_, the result will be:

![Image 04](https://raw.github.com/marcusbecker/NodeThunder/master/doc/images/image04.png)

Use **childPath** to better organize the lists below a node.

Example:
``@Thunderfield (cascade = true, childpath = "address")``

Result:

![Image 01](https://raw.github.com/marcusbecker/NodeThunder/master/doc/images/image01.png)