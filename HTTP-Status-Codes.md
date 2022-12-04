### 1xx: informational request

### 2xx: successful request

* 200: OK

* 201: Created (for POST method)

* 202: Accepted (for asynchronous/batch processing)

### 3xx: redirect

* 301: Permanet Redirect

* 302: Temporary Redirect

* 304: Not modified
may need to clear the browser/DNS cache data, or disable browser extensions

### 4xx: client error

* 400: Bad Request

* 401: Unauthorized (for user invalid credentials)

* 403: Forbidden (for user lack of privileges to access the resource)

* 404: Not found (for non-existing resource, or no permission to resource for security)

* 406: Not Acceptable (for request with unsupported content negotiation defined in header of Accept, Accept-Encoding or Accept-Language)

* 415: Unsupported Media Type (for request with unsupported format defined in header of Content-Type or Centent-Encoding)

### 5xx: server error


