Cascade routers are disegned for complex API that require to have different behavuoirs. Most of the time a single router is good enough to make everything. 

In this page we will try to create a simple site that also exposes and API endpoit. This is where cascade routers shine!

Before we start there are a few important concept that you must learn abount cascade routers.

- Cascade routers DO NOT replace standard routers but concatenate them.
- There is always a main router in cascade chains that is used when no prefix is matched. To set the main router just use "" as prefix. If no main router is set a default empty router will be used
- You can set custom handlers for 404 and 405 errors for every router to archive different style of errors

## Example

We first crete all of our handlers
```go
func apiA(w http.ResponseWriter, r *http.Request, _ *pantofola.ParameterList) {
	w.WriteHeader(200)
	fmt.Fprintf(w, "Api a <#\n"+r.RequestURI)
}

func apiB(w http.ResponseWriter, r *http.Request, _ *pantofola.ParameterList) {
	w.WriteHeader(200)
	fmt.Fprintf(w, "Api b :3\n"+r.RequestURI)
}

func hello(w http.ResponseWriter, _ *http.Request, _ *pantofola.ParameterList) {
	w.WriteHeader(200)
	fmt.Fprintf(w, "Hello from Pantofola-Rest!")
}
```

Now its time to create our site like this:
```
 - /
 - /api
      /a
      /b
```
Let's create the routers
```go
func main() {
        // create the api router and add RELATIVE paths
	apiRouter := router.MakeRouter()
	apiRouter.GET("/a", apiA)
	apiRouter.GET("/b", apiB)
        // we could also create a custom not found handler used only for /api/* paths
	// apiRouter.SetNotFoundHandler(apiNotFound)

        // create the main router that will handle /
        mainRouter := router.MakeRouter() 
        mainRouter.GET("/", hello)

        // create a cascade router and add the two sub routers with desired prefixes
	cascade := cascade.MakeCascade()
	cascade.Set("", mainRouter)  // set main router used when no prefix is matched
	cascade.Set("/api", apiRouter) // redirect /api/* paths to apiRouter

        // run cascade as router with a middleware because cascades are still router and are compatible with Middlwares
        http.ListenAndServe(":8080", middlewares.GlobalSimpleRequestLogging(cascade))
}
```
Done, our site is ready to go!
