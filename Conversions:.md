To perform conversions when passing Java objects to JCR or JCR nodes to Java, use the attribute **converter** of **ThunderField** annotation , from an implementation of the **iConverter** interface.

Example:

	@ThunderField(converter = ConverterJSonList.class)
	private List<String> members;

Class ConverterJSonList:

	...

	public class ConverterJSonList implements IConverter {

		public String toNode(Object source) {
			//convert a list of strings in a json array.
			...
		}
		public Object toClass(Property source) throws ValueFormatException, RepositoryException {
			//convert a json array in a list of strings.
			...
		}
	}

