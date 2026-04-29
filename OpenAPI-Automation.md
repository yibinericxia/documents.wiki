## OpenAPI Specification

Its specification can be of JSON or YAML.

### Version 3.0

* Metadata

** info

** servers

** externalDocs

* paths
contains endpoints with request and response models

* components
reusable components for request and response models, security schemes, etc.

* security
global definition for authentication and authorization

* tags
global definition to group endpoints

### Automatic Generation

* Design first

Design OpenAPI spec first, so some code generation tool can be used. If no code generation tool is used, it is recommended to map all components in the spec to code design with OpenAPI specific annotation, so it would be easier to generated the OpenAPI document from the code and compare it with the original design spec. Also map each operationId in the spec to the method name in the code for consistency between code and spec.

Apply Copilot and other AI tools if possible.

* Code first

### Tools

* [Redoc](https://redocly.com/docs/redoc)

* [Swagger UI](https://swagger.io/tools/swagger-ui/)

## OpenAPI Client

### Client Generation