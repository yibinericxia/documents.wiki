## Relational DB Configuration

### Hikari configuration with Spring Boot

```
spring:
  datasource:
    hikari:
      keepalive-time: ${KEEPALIVE_TIME:60000} #  1 minute
      max-lifetime: ${MAX_LIFETIME:1800000} # 30 minutes
      connection-timeout: ${CONNECTION_TIMEOUT:120000} # 2 minutes
      validation-timeout: ${VALIDATION_TIMEOUT:3000} # 3 seconds
      idle-timeout: ${IDLE_TIMEOUT:600000} # 10 minutes
```