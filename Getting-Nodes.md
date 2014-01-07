After transforming objects in java nodes, nodes can easily transform into objects.

To load a single object, noted as follows:

	...
	@ThunderEntity(propertyName = "id")
	public class Client {
	@ThunderField
	private int id;
	...

Where the node name is the value passed to the id attribute (in this case 1), the major forms are:
Passing the full address of the node:

	Node root = session.getNode("/content/nodethunder/1");
	NodeThunder nt = NodeThunder.create(session, root);
	Client clt = nt.popule(Client.class);

Passing the specific node to **popule** method:

	Node root = session.getNode("/content/nodethunder");
	NodeThunder nt = NodeThunder.create(session);
	Client clt = nt.popule(root.getNode("1"), Client.class);

Using the method **relocate** to reposition the root of tree nodes:

	Node root = session.getNode("/content/nodethunder");
	NodeThunder nt = NodeThunder.create(session, root);
	nt.relocate(root.getNode("1"));
	Client clt = nt.popule(Client.class);