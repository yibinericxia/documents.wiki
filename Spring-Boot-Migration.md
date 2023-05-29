### Migration from 1.x to 2.x

Please check your spring boot version and upgrade it to the 1.5.8 first before migrating it to 2.x. The following is the list of items for 1.5.8 migration
* package versions
```
plugin: sprint-boot
spring-boot-gradle-plugin: 1.3.x
=>
plugin: org.springframework.boot
spring-boot-gradle-plugin: 1.5.22.RELEASE
```

The following is the list of changes for 2.x migration:
* Sort & PageRequest
```
Sort.Direction direction = Sort.Direction.fromStringOrNull(aString);
Sort sort = new Sort(direction, properties);
PageRequest pr = new PageRequest(page, size, sort);
=>
Sort.Direction direction = Sort.Direction.fromOptionalString(aString);
Sort sort = Sort.by(direction, properties);
PageRequest pr = PageRequest.of(page, size, sort);
```

* Repository save(recordList), delete()
```
repo.findOne(id);
repo.save(recordList);
repo.delete(id);
repo.delete(recordList);
=>
repo.findById(id);
repo.saveAll(recordList);
repo.deleteById(id);
repo.deletetAll(recordList);
```

* Query String
```
@Query("select * from myTable mt where mt.col1 != 'aString')
=>
@Query("select * from myTable mt where mt.col1 <> 'aString')
```

* ErrorController & ErrorAttributes from autoconfigure.web to web.servlet.error
```
RequestAttributes requestAttributes = new ServletRequestAttributes(httpServletRequest);
Map<String, Object> errorAttributeMap = errorAttributes.getErrorAttributes(requestAttributes, includeStackTrace);
=>
WebRequest webRequest = new ServletWebRequest(httpServletRequest);
Map<String, Object> errorAttributeMap = errorAttributes.getErrorAttributes(webRequest, includeStackTrace);
```
