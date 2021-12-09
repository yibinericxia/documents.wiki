### Anotation

1. @Controller & @Service & @Repository

> They are at different layers in the design from top to bottom. @Controller should be used to control which service needs to be applied for presentation. @Service should be used at the business logic level. @Repository should be used for JPA for object mapping (ORM) or JDBC for data access (DAO)

> Normally DTOs (Data Transfer Object) are used at @Service layer for view/reporting and the pure plain database entity objects are for @Repository to retrieve rows from database.