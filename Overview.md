### Secure cookies
* JSESSIONID
> Add the following in the your application file web.xml
```
<session-config>
   <session-timeout>30</session-timeout>
   <cookie-config>
      <name>JSESSIONID</name>
      <secure>true<secure>
   </cookie-config>
</session-config>
```
* Cookie created at login
> Add the following right after ```Cookie cookie = new Cookie(...)```
```
cookie.setSecure(true);
```

### OAuth2

### Types

* [XSS](xss)

### Tools
* NMap
* BurpSuite
* Metasploit

### Acronyms
* CSRF: Cross-Site Request Forgery
* XSS: Cross-Site Scripting

**Reference**
* https://owasp.org