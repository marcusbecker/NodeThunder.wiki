# NodeThunder is 
an annotation-based framework that allows working with JCR Nodes using Java objects.
With NodeThunder is possible parses JCR Nodes for Java objects and Java objects to JCR Nodes easily.

_(pt-BR)_
**NodeThunder** é um framework baseado em annotation que permite trabalhar com Nós JCR utilizando objetos Java. 
Com o NodeThunder é possível fazer facilmente parses de nós JCR para objetos Java e objetos Java para nós JCR.

## Example:

Node nodeClient … //Node from a container that represents a client.
NodeThunder nt = NodeThunder.create(_session JCR_, _root Node_); 
Client client = nt.popule(nodeClient, Client.class);

or
	
List<Client> list = nt.list(nodeClient, Client.class);
_Save a node:_
Node noReturn = nt.save(client);

Simple as that.