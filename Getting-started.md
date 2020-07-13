# Install

First you need to install this library in your project:

`go get -u github.com/rickycorte/pantofola-rest`

# Create your first router

Now that you have installed the library you are ready to create your first router and setup your first handler!

```go
import (
	"fmt"
	"net/http"
	pantofola "github.com/rickycorte/pantofola-rest/router"
)

// hello is our first handler!
func hello(w http.ResponseWriter, _ *http.Request, _ *ParameterList) {
	w.WriteHeader(200)
	fmt.Fprintf(w, "HI sen(pi) <3")
}

// generic handler for a parametric route that prints available values by name
func writeData(w http.ResponseWriter, r *http.Request, p *pantofola.ParameterList) {
	w.WriteHeader(200)
	fmt.Fprintf(w, r.RequestURI+"\n\nUser: "+p.Get("user")
             +"\nActivity: "+p.Get("activity")+"\nComment: "+p.Get("comment"))
}

func main() {

    mainRouter := router.MakeRouter() // create the main router used by our app
	
    // we add our handler as the main router
    mainRouter.GET("/hello", hello) 
	
    // let's make some parametric handlers
    mainRouter.GET("/activity/:user", writeData)
    mainRouter.GET("/activity/:user/:activity", writeData)
    mainRouter.GET("/activity/:user/:activity/comments/:comment", writeData)

    http.ListenAndServe(":8080", mainRouter) // start the server end enjoy your REST API!
}

```

```