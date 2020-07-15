Middlware are a way to custumize handler or router behaviour.

By default pantofola-rest comes with some middlewares: `no-cache`, `cors`, `simple logging`. All of them comes in two versions: a global router version and a single handler version.

## Using middlewares

Let's make an example, lets suppose that we want to make a simple api that logs all the requests handler by a router. We also want to set a no-cache policy only for `/test` route.

```go
func helloApi(w http.ResponseWriter, r *http.Request, _ *pantofola.ParameterList) {
	w.WriteHeader(200)
	fmt.Fprintf(w, "Hello from api!"+r.RequestURI)
}

func test(w http.ResponseWriter, _ *http.Request, _ *pantofola.ParameterList) {
	w.WriteHeader(200)
	fmt.Fprintf(w, "test")
}

func main() {
        mainRouter := router.MakeRouter() // we create a new router
        apiRouter.GET("/", helloApi) 
        apiRouter.GET("/test", middlewares.NoCache(test)) // lets create our test path with disabled cache

        // lets add loggin to whole router
        http.ListenAndServe(":8080", middlewares.GlobalSimpleRequestLogging(apiRouter)) 
}
```
Done. Our simple api is finished an ready!

## Creating middlwares

To make custom middlwares you just have to write a couple of lines of code.

For example let's review no-cache middleware code.

Single handler:
```go
func NoCache(handler router.RequestHandler) router.RequestHandler {

        // we return a new handler function that does what we want (here we set the cache header)
	return func(w http.ResponseWriter, r *http.Request, p *router.ParameterList) {
		w.Header().Set("Cache-Control", "no-cache")  // do middleware work 
		handler(w, r, p)                             // run the wrapped handler
	}
}
```
That was pretty easy right? Let's jump in a global middlware, there middleware are a bit diffrent because they must create a wrapper of a `http.Handler`

No-cache global:
```go
// create a provate handler used to extend ServeHTTP
type noCacheRouter struct {
	inner http.Handler
}

// run middlware processing and the call the handler
func (lr *noCacheRouter) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Cache-Control", "no-cache")
	lr.inner.ServeHTTP(w, r)
}

// GlobalNoCache returs a router with Cache-Control header set to no-cache for all the paths
func GlobalNoCache(router http.Handler) http.Handler {

	return &noCacheRouter{inner: router}
}
```