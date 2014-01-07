NodeThunder is an annotation-based framework that allows working with JCR Nodes using Java objects.
With NodeThunder is possible parses JCR Nodes for Java objects and Java objects to JCR Nodes easily.

Example:

	Node nodeClient … //Node from a container that represents a client.
	NodeThunder nt = NodeThunder.create(_session JCR_, _root Node_); 
	Client client = nt.popule(nodeClient, Client.class);//Retrieve a node

or
	
	List<Client> list = nt.list(nodeClient, Client.class);
	Node noReturn = nt.save(client);//Save a node

Simple as that.

[Using annotations](https://github.com/marcusbecker/NodeThunder/wiki/Using-annotations)

[Working with lists](https://github.com/marcusbecker/NodeThunder/wiki/Working-with-lists)

[Getting Nodes](https://github.com/marcusbecker/NodeThunder/wiki/Getting-Nodes)

[Filtering objects](https://github.com/marcusbecker/NodeThunder/wiki/Filtering-objects)

[Conversions](https://github.com/marcusbecker/NodeThunder/wiki/Conversions)

[Changing behavior of the annotations](https://github.com/marcusbecker/NodeThunder/wiki/Changing-behavior-of-the-annotations)

### (pt-BR)
**NodeThunder** é um framework baseado em annotation que permite trabalhar com Nós JCR utilizando objetos Java. 
Com o NodeThunder é possível fazer facilmente parses de nós JCR para objetos Java e objetos Java para nós JCR.

[Inicio](https://github.com/marcusbecker/NodeThunder/wiki/Inicio)
