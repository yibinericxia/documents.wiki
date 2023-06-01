Use Database Tools

Use Docker

Use embedded runtime database

### Custom Sequence Generator Test
We can use H2 memeory db for testing. There are two options: 1) use hibernate.cfg.xml 2) use the hibernate property file
* Use hibernate.cfg.xml under resources/ for H2 database configuration
```
```
Along with hibernate.cfg.xml, we can have a simple code below:
```
```
 
* Use the hibernate property file, such as hibernate-test.properties
```
```
We will retrieve properties from the file and configure them:
```
```


### JDBC Tuning
In Apache Tomcat application server the following attributes for JDBC connection pool need to be adjusted for performance
* initialSize: the initial size of connections when the connection pool starts
* maxActive: the max number of active connections allocated at the same time
* minIdle: the min number of active connections established
* maxIdle: the max number of connection kept in the pool at all times
* timeBetweenEvictionRunsMillis: the number of milliseconds to sleep between runs of the idle connection validation/cleaner thread
* minEvictableIdleTimeMillis: the min number of milliseconds  an object may sit idle before it is eligible for eviction
* removeAbandoned: the flag for removing abandoned connections if they exceed removeAbandonedTimeout
* removeAbandonedTimeout: the number of seconds of timeout before a connection can be removed

### Debugging

1. Turn on the debug mode, for example, add the following in the application property file in Spring project using JPA
```
spring.jpa.show-sql=true
```

2. Dump the HQL query string, such as query.unwrap(org.hibernate.Query.class).getQueryString() if JPA is used

3. Catch exception locally using try/catch 

### Test Data Generation

Some privacy laws and regulations, such as PCI, HIPAA, etc, do not allow sensitive production data to be used for developing, testing and quality assurance. Data obfuscation is normally used on sensitive information, like customer names, telephone numbers, addresses, SSN, bidding price. Obfuscate or mask data is often to shuffle (change the order of digits/letters), redact and blank/null (###-##-1234 for SSN). Synthetic data can also be created to mock the production data, especially for initial development. How to ensure data integrity, including table relationship, functional and technical data consistency, is a big challenge for test data generation.

