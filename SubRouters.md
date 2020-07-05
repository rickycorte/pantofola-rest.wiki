# Creating a subrouter

A subrouter is a router that bundles a set of other subrouters or handlers under the same path.

For exaple we want to add `/api/a` and `/api/b`to our application and make sure we can change `/api` prefix at any time withour worring about updateding all the routers. Here subrouters come to shine!

Let's create our api subrouter:

```go

// first we create two new api handlers for our application

func apiA(r *router.Request) {
	r.Reply(200, nil, "Api A :#")
}

func apiB(r *router.Request) {
	r.Reply(200, nil, "Api B :3")
}

func main() {

    //...

    // we create a new router
    apiRouter := router.MakeRouter()

    // we add relative api path to the subrouter
    apiRouter.AddHandler("/a", apiA)
    apiRouter.AddHandler("/b", apiB)
    
    // we add our subrouter to the main one and set its path
    mainRouter.AddSubRouter("/api", apiRouter)

    //...

}

```
Easy right? Now you can visit `/api/a` and `/api/b` and see your handlers being called!

Remember you can also set a default handler for the api router if you want to create a custom reply for `/api/*` paths
