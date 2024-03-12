### SOAP

SOAP web service 

### Pros
* Security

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