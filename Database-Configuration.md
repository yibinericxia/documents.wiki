## Relational DB Configuration

### Hikari configuration with Spring Boot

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
```