NodeThunder é um framework baseado em annotation que permite trabalhar com Nós JCR utilizando objetos Java. 

Com o NodeThunder é possível fazer facilmente parses de nós JCR para objetos Java e objetos Java para nós JCR.

Ex.:
Node nodeClient … //Nó de um container JCR que representa um cliente.
	
NodeThunder nt = NodeThunder.create(sessão JCR, raiz dos nós JCR); 

Client client = nt.popule(nodeClient, Client.class);

ou
	
List<Client> list = nt.list(nodeClient, Client.class);

Para gerar um nó:

Node noReturn = nt.save(client);

Simples assim.

Uso de anotações

Configurarndo uma classe:

Para gerar um nó em um container JCR, é necessário um nome para este nó, neste caso, a primeira anotação de classe deve especificar qual será o nome do nó, neste caso o framework permite especificar um nome fixo e um nome dinâmico.

@ThunderEntity(name = "client") // Nome fixo

ou

@ThunderEntity(propertyName = "id") // Nome dinâmico, que usará o valor da propriedade id para obter o nome do campo.






Obs: Você pode anotar um campo para receber o valor do nome do nó: @ThunderField(setPropertyName = true)


Para anotar os campo, basta utilizar @ThunderField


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


A saída do código abaixo:

Session session =... //getSession()

Client clt = new Client();

clt.setId(1);
clt.setName("M. Becker");
clt.setEmail("meumundojava@gmail.com");

Node root = session.getNode("/content/nodethunder");

NodeThunder nt = NodeThunder.create(session, root);

nt.save(clt);
Resultará na seguinte estrutura:



Caso necessário que o nome da propriedade do nó, seja diferente da propriedade da classe,  o NodeThunder prove o atributo name:

@ThunderField(name = "code")
private Integer codigo;

Para obter o nome do nó, caso ele seja dinâmico, utilize setPropertyName passando true:

@ThunderField(setPropertyName = true)
private String nodeKey;


Trabalhando com listas.

O NodeThunder oferece algumas funcionalidades úteis para se trabalhar com listas.
O primeiro deles é o cascade:

@ThunderField(cascade = true)
private List<Object> list;

Setando cascade para true, todos os objetos da lista serão salvos juntos com o objeto principal. Para popular a lista quando carregar o objeto principal, utilize:

@ThunderField(lazy = false)


Para o exemplo abaixo:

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


Obs: Para as listas, a propriedade name é ignorada.


@ThunderEntity(name = "address")
public class Address {

	@ThunderField
	private String name;

	@ThunderField
	private String description;

//get, set ...

}

A saída do código abaixo:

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

Resultará na seguinte estrutura:




Ao invés de utilizar a propriedade name para salvar cada item da lista, poderia ser utilizado a propriedade  propertyName, tornando o conteúdo mais legível. Ex:

Substituindo @ThunderEntity(name = "address"), por @ThunderEntity(propertyName = "description"), o resultado será:


Utilze childPath para organizar melhor as listas abaixo de um nó.

Por exemplo: 
@ThunderField(cascade = true, childPath="address")

Resultará:


Carregando Nós

Depois de tranformar objetos Java em Nós, poderá facilmente transformar Nós em objeto Java.

Para carregar um objeto único, anotado da seguinte forma:

...
@ThunderEntity(propertyName = "id")
public class Client {
@ThunderField
private int id;
...

Onde o nome do nó será o valor passado para o atributo id (neste caso 1), as principais formas são:

Passando o endereço completo do nó:

Node root = session.getNode("/content/nodethunder/1");
NodeThunder nt = NodeThunder.create(session, root);
Client clt = nt.popule(Client.class);


Passando o nó especifico para o método popule:

Node root = session.getNode("/content/nodethunder");
NodeThunder nt = NodeThunder.create(session);
Client clt = nt.popule(root.getNode("1"), Client.class);

Utilizando o método relocate, para reposicionar a raiz da àrvore de nós.

Node root = session.getNode("/content/nodethunder");
NodeThunder nt = NodeThunder.create(session, root);
nt.relocate(root.getNode("1"));
Client clt = nt.popule(Client.class);

Procurar pelo objeto utilizando o nome e valor do atributo do nó:

Node root = session.getNode("/content/nodethunder");
NodeThunder nt = NodeThunder.create(session, root);
Client clt = nt.populeByField("id", "1", Client.class);


Obs: O método populeByField, perde em performace para demais métodos.



Carregar listas é tão fácil quanto carregar objetos únicos, basta utilizar o método list ao invés de popule.

Exemplo:

Node root = session.getNode("/content/nodethunder");
NodeThunder nt = NodeThunder.create(session, root);

List<Client> clt = nt.list(Client.class);

Para carregar as listas dentro dos objetos principais, defina o atributo lazy da anotação @ThunderField para false:

@ThunderField(cascade = true, lazy = false)

Filtrando objetos.

Caso esteja trabalhando com uma árvore mista, onde o nó contenha tipos diferentes de objetos, para utilizar corretamente o NodeThunder, é necessário marcar o tipo correto da classe. A primeira forma é deixar o framework cuidar disso, a segunda é utilizar mixinTypes.
Exemplo utilizando setAutoSetCustomProperty:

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


Resultado:


O NodeThunder adiciona a propriedade NodeThunderType com o valor do nome da classe ao nó. A vantagem dessa abordagem é que ao tentar popular um Client utilizando o nó de outro tipo (Car por exemplo), receberá uma IllegalArgumentException, ao invés de objetos populados de forma errada.


Para listar os objetos de uma árvore mista, passe true para o atributo filterByNodeType do método list:

Node root = session.getNode("/content/nodethunder");
NodeThunder nt = NodeThunder.create(session);
List<Client> clt = nt.list(root, Client.class, true);

Utilizar mixinTypes exige que o tipo já esteja previamente cadastrado no repositório, mas é a abordagem recomendada.

O framework permite que você declare o tipo utilizando a propriedade propertyType da anotação ThunderEntity:

@ThunderEntity(propertyName = "id", propertyType="nthunder:Client")

O resultado obtido:


Obs: Para obter os tipos use:  @ThunderField(setMixinType = true) String[] mixin;


Trabalhar com mixinTypes facilita a utilização de querys JCR. Para executar uma query JCR o NodeThunder provê o método queryList:

NodeThunder nt = NodeThunder.create(session);
List<Client> clt = nt.queryList(
"select * from [nthunder:Client] where ISCHILDNODE('/content/nodethunder/')", Client.class);

Quando se trabalha com mixinTypes em uma árvore mista, o filtro de objetos é feito automaticamente, não gerando exceções de conversão.

Conversões:

Para realizar conversões ao passar objetos Java para o JCR ou nós JCR para o Java, utilize o atributo converter da anotação @ThunderField, passando uma implementação da interface IConverter

Exemplo:

@ThunderField(converter = ConverterJSonList.class)
private List<String> members;

Classe ConverterJSonList:
...

public class ConverterJSonList implements IConverter {

	public String toNode(Object source) {
		//convert a list of strings in a json array.
		...
	}
	public Object toClass(Property source) throws 
ValueFormatException, RepositoryException {
		//convert a json array in a list of strings.
		...
	}
}
Alterando comportamento em tempo de execução.

Para alterar o comportamento do atributo lazy em pontos especificos da aplicação, utilize BuildConfig.

Para definir que uma lista deve ser carregada junto com o objeto principal, utilize o método include do BuildConfig, para não carregar a lista, utilize exclude.

Exemplo:

Node root = session.getNode("/content/nodethunder");
NodeThunder nt = NodeThunder.create(session, root);

BuildConfig config = nt.getBuildConfig();
config.include("address");
config.exclude("products");

List<Client> clt = nt.list(Client.class);

