## API Design

There are two popular API specifications: 1) [OpenAPI Specification](https://www.openapis.org/) (OAS) also known as Swagger and 2) [Restful API Modeling Language](https://raml.org/) (RAML). The former has more users than the latter. API-first & Security-oriented design consists of the following important aspects:

### Versioning
1. Use /v1/ or /api/v1/ as a base url in the server url path in front of the resource endpoint
   easy to route via ingress/gateway and cache
2. Use version=v1 as a query parameter in the resource endpoint
   easy to default to
3. Use HTTP header
4. Use custom content negotiation

### Paths and Operation Methods
1. No verbs in the path. Use plurals and kebab-case in static path for resource collection. Use lowerCamel for path/query parameters for unique resource. For example, /static-paths/files?maxSize=123456&includeHidden=true.
2. Use path parameter for identifying specific resource and improving readability. Use query parameter for query function modification, such as filtering, sorting, paginating, etc.
3. Use HTTP methods for resource operations. Strictly follow Idempotent policy on GET, PUT, PATCH, DELETE. GET is read-only and cache-save without request body (the response body should be [] with 200 status code for resource collection). No request body for DELETE as well. Use 201 status code for POST which should return the response body with the format via [Content-Type](http-content-type) header.
4. Pay attention to the difference between POST (non-idempotent) and PUT (idempotent). See the [link](https://restfulapi.net/rest-put-vs-post) for details.

### Data-centered
Consider data in groups used by all the flows in various scenarios, such as UI in client-server tradition or system to system in automation fashion. API first requires logic designs implemented in the backend which should not be limited to UI. In the system-to-system flow, the UI might be for internal use only without facing any clients.

Data formats
* JSON
* XML
* RSS
* HTML
* PHP
* Text

### JSON & XML data via Jackson libraries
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

### Security & Monitoring
Use Authorization via the following ways:
* Bearer Token
* OAuth
* JWT Bearer
* API Key

Web API should use POST instead of GET for sensitive data to avoid caching, storing in browser history and limitations on data

### Resource mapping

### Usability & Flexibility
* Catalog APIs into clean categories 
* Easy to comprehend and use including being consistent and logical
* Allow to search/sort and limit data by pagination
* Easy to debug with the [status code](http-status-codes)
* Support multiple platforms including Cloud, Mobile, IoT

## API Documentation

### OpenAPI v3

Use GitHub Actions to automatically generate JSON schemas and OpenAPI documentation, as well as test runs for code coverages and analysis metrics. See [OpenAPI Automation](openapi-automation) and [Flows](flows) for more details.

### API Linting

[Spectral](https://stoplight.io/open-source/spectral) is a JSON/YAML linter which is often used to check rulesets for OpenAPI document, Postman collection, Kubernetes configuration, GitHub Action, etc.


## Validation & Test

Functional Testing Automation
* Query parameter validation
* Request body validation
* Output validation
* Feature coverage

Non-functional Testing
* Performance
* Usability
* Liability

Security Testing
* Authorization
* Authentication (RBAC)
* Please refer [this](security-overview) for more details

Test using [Postman](https://www.postman.com/automated-testing/)

[Test](microservice-test)

### References
* https://swagger.io/specification/
* https://editor-next.swagger.io/

