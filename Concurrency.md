[go-app](https://github.com/maxence-charriere/go-app) and all [event handlers](https://github.com/maxence-charriere/go-app/wiki/Declarative-Syntax#event-handlers) registered from HTML elements are executed on the **main goroutine** (Also refered as the UI goroutine).

## Event handlers and blocking calls

Apps often require to perform requests to an API. Those requests are blocking operation and can take seconds.

Performing blocking operations directly in [event handlers](https://github.com/maxence-charriere/go-app/wiki/Declarative-Syntax#event-handlers) may result in unresponsiveness in the UI. **Those should be performed in another goroutine**.

```go
func (c *myCompo) OnClick(ctx app.Context, e app.Event) {
    go func() {
        // Blocking operations...
    }()
}
```

## Dispatch

Once you performed a blocking operation on another goroutine. The thing you want to do next is to update components back on the main goroutine.

This is done by calling the [Dispatch](https://pkg.go.dev/github.com/maxence-charriere/go-app/v6/pkg/app?tab=doc#Dispatch) function.

```go
func (c *myCompo) OnClick(s app.Value, e app.Event) {
    go func() {
        // Blocking operations...

        app.Dispatch(func() {
            // Update component fields...
            c.Update()
        })
    }()
}
```
