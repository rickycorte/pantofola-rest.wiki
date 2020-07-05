# Middlewares

Middlwares are a way to customize the exection of a HTTP request. You can easly create your own middlewares and chain them how you want.

Any middleware can stop the chain execution that will always end with and handler. They can be applied at different levels to archive what you want.

For example you can add middleware to router, subrouter and handler level!

Every middleware chain is evaluated from the top router until the handler is reached.

How this can be useful?

This can be used in various ways but let's try to make a simple example. We could add to the main router a loggin middleware to log every request that reached our server and then add a auth middleware only to the api router to protect only `/api` path without adding the middleware to every single handler.

# Create your first middleware

Middlewares are just go functions, so let's create a middleware that logs a string before and after of handler:

```go

func logMiddleware(r *router.Request, next *router.MiddlewareChain) {
	fmt.Println("Before handler")
	next.Next(r)
	fmt.Println("After handler")
}
```
That's it! Just remember to call `next.Next(...)` to make the chain go forward, otherwise the chain will end and the request will never reach the next middleware (or the handler)

This is an example of a middleware that kills the chain:
```go
func killMiddleware(r *router.Request, next *router.MiddlewareChain) {

    // reply with 404 to the user and terminate the chain
	r.Reply(404, nil, "KillMiddleware killed your request!")
}
```

# Create middleware chain on handlers

You can create chains of middleware that run before an handler by simply supplying a ordered list to the router

For example:
``` go 
mainRouter.AddHandlerChain("/longChain", []router.Middleware{middlewareA, middlewareB}, hello)
```

In this example the call order will be `middlwareA` -> `middlwareB` -> `hello`

# Add a middleware to the router

We can add a new middleware to the end of the execution chain of a router with
```go
mainRouter.UseMiddleware(logMiddleware)
```

Remember, every kind of chain has no limit on the number of middlewares!