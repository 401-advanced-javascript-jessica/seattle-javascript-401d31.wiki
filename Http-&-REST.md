# HTTP

HTTP stands for Hypertext Transfer Protocol. It's a stateless, application-layer protocol for communicating between distributed systems

Communication between a host and a client occurs, via a request/response pair.

[URL](https://cdn.tutsplus.com/net/authors/jeremymcpeak/http1-url-structure.png)

## Request Verbs

* GET: fetch an existing resource. The URL contains all the necessary information the server needs to locate and return the resource.
* POST: create a new resource. POST requests usually carry a payload that specifies the data for the new resource.
* PUT: update an existing resource. The payload may contain the updated data for the resource.
* DELETE: delete an existing resource.

## Status Codes

1xx: Informational Messages
All HTTP/1.1 clients are required to accept the Transfer-Encoding header.

This class of codes was introduced in HTTP/1.1 and is purely provisional. The server can send a Expect: 100-continue message, telling the client to continue sending the remainder of the request, or ignore if it has already sent it. HTTP/1.0 clients are supposed to ignore this header.

### 200s

* 200 OK:
* 202 Accepted: the request was accepted but may not include the resource in the response. 
* 204 No Content: there is no message body in the response.
* 205 Reset Content: indicates to the client to reset its document view.
* 206 Partial Content: indicates that the response only contains partial content. 

###300s: Redirection

* 301 Moved Permanently: the resource is now located at a new URL.
* 303 See Other: the resource is temporarily located at a new URL. The Location response header contains the temporary URL.
* 304 Not Modified: the server has determined that the resource has not changed and the client should use its cached copy. 

### 400s
* 400 Bad Request: the request was malformed.
* 401 Unauthorized: request requires authentication. 
* 403 Forbidden: server has denied access to the resource.
* 405 Method Not Allowed: invalid HTTP verb used in the request line, or the server does not support that verb.
* 409 Conflict: the server could not complete the request because the client is trying to modify a resource that is newer than the client's timestamp. 

### 500s Server Error

500 Internal Server Error
501 Not Implemented: the server does not yet support the requested functionality.
503 Service Unavailable: this could happen if an internal system on the server has failed or the server is overloaded. 

#APIs: Swagger

Swagger tools takes the hard work out of generating and maintaining your API docs, ensuring your documentation stays up-to-date as your API evolves.

Documentation can be auto-generated from an API definition. But what if your existing API doesn’t have a definition? We offer the open source Swagger Inflector to generate the OpenAPI definitions during runtime. If you want to speed up this process, you and your team can also try Swagger Inspector to automatically generate the OpenAPI file for any end point.

Your API's internal and external consumers should easily discover all available versions of your API with the required information on how to consume it. 