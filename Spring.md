## Annotations

### @Controller & @Service & @Repository

They are at different layers in the design from top to bottom. @Controller should be used to control which service needs to be applied for presentation. @Service should be used at the business logic level. @Repository should be used for JPA for object mapping (ORM) or JDBC for data access (DAO)

Normally DTOs (Data Transfer Object) are used at @Service layer for view/reporting and the pure plain database entity objects are for @Repository to retrieve rows from database.

### @Entity @Query, @Transactional
JPA associated annotations

### @Autowired
Explicit constructor is preferred compared to using @Autowired for dependency tracking and testing purpose.

### @RestController & @ExceptionHandler @ControllerAdvice @ResponseStatus
Always use ResponseEntity<> for rest API return object. We will need to define an error handler method/class to use @ExceptionHandler or @ControllerAdvice. 

If we just need a simple error response, such as 404, we could use @ResponseStatus to annotate our exception class which is derived from RuntimeException or HttpResonseException. This works even if the rest API does not return ResponseEntity.