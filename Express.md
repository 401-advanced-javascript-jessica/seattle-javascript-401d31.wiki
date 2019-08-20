## Middleware

Middleware functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle. These functions are used to modify req and res objects for tasks like parsing request bodies, adding response headers, etc.

Middleware functions can:

* Execute any code.
* Make changes to the request and the response objects.
* End the request-response cycle.
* Call the next middleware function in the stack.

### Application Level Middleware

Bind application-level middleware to an instance of the app object by using the app.use() and app.METHOD() functions, where METHOD is the HTTP method of the request that the middleware function handles (such as GET, PUT, or POST) in lowercase.

### Router Level Middleware

Router-level middleware works in the same way as application-level middleware, except it is bound to an instance of express.Router().

### Error Handling Middleware

Define error-handling middleware functions in the same way as other middleware functions, except with four arguments instead of three, specifically with the signature (err, req, res, next)):

### Note:
One of the most important things about middleware in Express is the order in which they are written/included in your file; the order in which they are executed, given that the route matches also needs to be considered.

### Examples:

#### body-parser
This is used to parse the body of requests which have payloads attached to them.

#### cookie-parser
It parses Cookie header and populate req.cookies with an object keyed by cookie names.

#### express-session
It creates a session middleware with the given options. We will discuss its usage in the Sessions section.