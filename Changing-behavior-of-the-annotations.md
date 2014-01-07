To change the behavior of the **lazy** attribute on specific points of the application, use the  **BuildConfig**.

To set a list that should be charged along with the main object, use the **include** method of **BuildConfig**, not to load the list, use **exclude**.

Example:

	Node root = session.getNode("/content/nodethunder");
	NodeThunder nt = NodeThunder.create(session, root);

	BuildConfig config = nt.getBuildConfig();
	config.include("address");
	config.exclude("products");

	List<Client> clt = nt.list(Client.class);

