## Java libraries

### Jackson libraries
Use ObjectMapper and XmlMapper for JSON and XML data
```
try {

// JSON to Java Object
InputStream inputStream = reponse.body().asInputStream();
ObjectMapper jsonMapper = new ObjectMapper();
jsonMapper.setSerializationInclusion(Include.NON_NULL);
MyObject myJavaObject = jsonMapper.readValue(inputStream, MyObject.class);
// JSON from Java Object
File file = File.createTempFile(...);
jsonMapper.writeValue(file, myObject);

// XML from Java Object
XmlMapper xmlMapper = new XmlMapper();
xmlMapper.setSerializationInclusion(Include.NON_EMPTY);
String xmlString = xmlMapper.writeValueAsString(myObject);
File file = new File(...);
xmlMapper.writeValue(file, myObject);
// XML to Java Object
MyObject myObject = xmlMapper.readValue(xmlString, MyObject.class);

} catch (...) {
...
}
```

### JAXB (Java Architecture for XML Binding) for XML 
Powerful library to bind XML data to Java objects

1. automatic generation of Java class from XML schemas or existing XML documents
2. easy marshalling Java objects to XML and unmarshalling XML to Java objects

```
// marshal Java object to XML header
JAXBContext context = JAXBContext.newInstance(MyObject.calss);
Marshaller marshaller = context.createMarchaller();
marshaller.setProbperty(Marchaller.JAXB_FREGMENT, true);
JAXBElement header = new JAXBElement(...);
FileWriter writer = new FileWriter(file);
marshaller.marshal(header, writer);
...

// 
Unmarshaller unmarshaller = context.createUnmarshaller();
MyObject = unmarshaller.unmarshal(inputStream);
```