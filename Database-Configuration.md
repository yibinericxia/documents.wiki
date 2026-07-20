## Relational DB Configuration

### Hikari configuration with Spring Boot

The typical configuration is as follows:
```
spring:
  datasource:
    hikari:
      validation-timeout: ${VALIDATION_TIMEOUT:5000} # 5 seconds
      connection-timeout: ${CONNECTION_TIMEOUT:60000} # 1 minute
      keepalive-time: ${KEEPALIVE_TIME:120000} #  2 minutes
      idle-timeout: ${IDLE_TIMEOUT:600000} # 10 minutes
      max-lifetime: ${MAX_LIFETIME:1800000} # 30 minutes
      maximum-pool-size: ${MAXINUM_POOL_SIZE:60}
      data-source-properties:
        ...
```

For long-running queries, the following settings need attention:

* spring.datasource.hikari.max-lifetime
* spring.datasource.hikari.leak-detection-threshold
* spring.datasource.hikari.data-source-properties.socketTimeout

If needed, two data sources are recommended, one for fast queries and another for slow ones. 
```
spring:
  datasource:
    primary:
      # ... jdbc-url, hikari settings ...
    secondary:
      # ... jdbc-url, hikari settings ...
```

Two pools can be used if fast and slow queries in the same database:
```
spring:
  datasource:
    ......
    # Pool 1: 
    primary:
      hikari:
        pool-name: Primary-Pool
        ......
    # Pool 2: 
    secondary:
      hikari:
        pool-name: Secondary-Pool
        ......
```
