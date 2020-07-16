Serving static files is not the main focus of this library, but still a little help is offered to the user.

The library comes with a wrapper of the standard `http.FileServe` that can be used as handler.
For example we want to serve files on `/files/*` path:
```go
mainRouter := router.MakeRouter()
mainRouter.GET("/files/:*", staticfiles.Serve("static", notFoundHandler))
```
Now its time to explain all the paramters:
- `/:*` asks the router to match all the next url block into a single paramter named `*`
- `static` (first paramter of serve) is the name of the root folder where our static files are (eg `/files/index.html` will load `static/index.html`)
- `notFoundHandler` is a `router.RequestHandler` called when no file is found with the required name, this is usefull to custumize error pages

Node: `/:*` can be used to match `/*` paths, in this case `/` and `/index.html` will match the same file