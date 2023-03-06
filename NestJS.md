### Introduction
Nest (NestJS) is a framework based on Node.js for building server-side application with the architecture inspired by [Angular](https://angular.io/). If you are familiar with Angular & [Spring](spring) framework, it should be quite easy to understand its annotation and design structure.

### Useful packages
1. @nestjs/config: a package (using dotenv internally) provides ConfigModule & ConfigService for configuration management 
2. @nestjs/passport: a package for authentication
2. @nestjs/graphql: a package for GraphQL
3. @nestjs/event-emitter:a package for events
4. @nestjs/swagger: see below

### API documentation
Like other service application framework, we can also use Swagger to generate API documents using
```
npm i --save @nestjs/swagger swagger-ui-express
```

**Reference**
* https://docs.nestjs.com
* https://npmjs.com