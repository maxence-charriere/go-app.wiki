[go-app](https://github.com/maxence-charriere/go-app) and all [event handlers](https://github.com/maxence-charriere/go-app/wiki/Declarative-Syntax#event-handlers) registered from HTML elements are executed on the main goroutine.

## Event handlers and blocking calls

Apps often require to perform requests to an API. Those requests are blocking operation and can take seconds.

Performing blocking operations directly in [event handlers](https://github.com/maxence-charriere/go-app/wiki/Declarative-Syntax#event-handlers) may result in unresponsiveness in the UI. **Those should be performed in another goroutine**.