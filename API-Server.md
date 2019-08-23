## router.param(name, callback)
Adds callback triggers to route parameters, where name is the name of the parameter and callback is the callback function. 

* req, the request object.
* res, the response object.
* next, indicating the next middleware function.
* The value of the name parameter.
* The name of the parameter.

The behavior of the router.param(name, callback) method can be altered entirely by passing only a function to router.param(). 

## Types of Middleware
Mongoose has 4 types of middleware: document middleware, model middleware, aggregate middleware, and query middleware. Document middleware is supported for the following document functions. In document middleware functions, this refers to the document.

* validate
* save
* remove
* init (note: init hooks are synchronous)
Query middleware is supported for the following Model and Query functions. In query middleware functions, this refers to the query.

* count
* deleteMany
* deleteOne
* find
* findOne
* findOneAndDelete
* findOneAndRemove
* findOneAndUpdate
* remove
* update
* updateOne
* updateMany
Aggregate middleware is for MyModel.aggregate(). Aggregate middleware executes when you call exec() on an aggregate object. In aggregate middleware, this refers to the aggregation object.

aggregate
Model middleware is supported for the following model functions. In model middleware functions, this refers to the model.

insertMany
All middleware types support pre and post hooks. How pre and post hooks work is described in more detail below.

Pre
Pre middleware functions are executed one after another, when each middleware calls next.

Post middleware
post middleware are executed after the hooked method and all of its pre middleware have completed.