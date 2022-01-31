The overall architecture of Dyve consists of two applications that are essential:

* "core" is the main Dyve app. It will fetch new data from the providers, forward update requests to them and provide an API for the frontend to display the data.
* "frontend" is a react app displaying the provided data.

In addition to that, Dyve needs provider applications to actually retrieve apps, pipelines, etc. from platforms. Providers are just http endpoints that adhere to a given standard. 

![Architecture](https://github.com/joscha-alisch/dyve/blob/main/docs/img/architecture.png)

We provide an SDK in Golang to quickly build a new provider. For example, the interface for building an application provider looks as follows:

```go
type AppProvider interface {
    ListApps() ([]App, error)
    GetApp(id string) (App, error)
}
```

## Repo structure

* the code for the core app can be found at `internal/core`
* the code for the frontend can be found at `frontend`
* the SDK can be found at `pkg/sdk`
* the included providers can be found at `internal/provider`


