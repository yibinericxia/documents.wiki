## Java libraries

### Jackson libraries
Use ObjectMapper and XmlMapper for JSON and XML data
```
// JSON
ObjectMapper jsonMapper = new ObjectMapper();
jsonMapper.setSerializationInclusion(Include.NON_NULL);
MyJavaObject myJavaObject = jsonMapper.readValue(inputStream, MyJavaObject.class);

// XML
XmlMapper xmlMapper = new XmlMapper();
xmlMapper.setSerializationInclusion(Include.NON_EMPTY);
String xmlString = xmlMapper.writeValueAsString(myJavaObject);
```

### JAXB (Java Architecture for XML Binding) for XML 
Powerful library to bind XML data to Java objects

1. automatic generation of Java class from XML schemas or existing XML documents
2. easy marshalling Java objects to XML and unmarshalling XML to Java objects

```
// marshal MyJavaObject4XmlData to XML header
JAXBContext context = JAXBContext.newInstance(MyJavaObject4XmlData.calss);
Marshaller marshaller = context.createMarchaller();
marshaller.setProbperty(Marchaller.JAXB_FREGMENT, true);
JAXBElement header = new JAXBElement(...);
FileWriter writer = new FileWriter(file);
marshaller.marshal(header, writer);
...

// 
Unmarshaller unmarshaller = context.createUnmarshaller();
MyJavaObject4XmlData = unmarshaller.unmarshal(inputStream);
```