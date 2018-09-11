## Include .css files

CSS files must be located in `YOUR_REPO/resources/css`.

The default behavior is that **all the .css files within this directory are
included** into the HTML based
[elems](https://godoc.org/github.com/murlokswarm/app#Elem) that support CSS:

* [Window](https://godoc.org/github.com/murlokswarm/app#Window)
* [Page](https://godoc.org/github.com/murlokswarm/app#Page)

## Include specific .css files

Some scenarios requires to just include specific .css files rather than the full
css directory.
This can be done by implementing the
[Configurator](https://godoc.org/github.com/murlokswarm/app#Configurator)
interface on the [compo](https://godoc.org/github.com/murlokswarm/app#Compo)
used as the root of the
[elem](https://godoc.org/github.com/murlokswarm/app#Elem).

Here is how it would be done on the hello example:

```go
// Hello is a hello world component.
type Hello struct {
    Name string
}

// Config satisfies the app.Configurator interface.
// It allows to configure the HTML layout of a window or page.
func (h *Hello) Config() app.HTMLConfig {
    return app.HTMLConfig{
        CSS: []string{
            app.Resources("css", "hello.css"), // resources/css/hello.css
        },
    }
}

// Render returns a string that describes the component markup.
func (h *Hello) Render() string {
    return `<div class="Hello">...</div>`
}
```

Note that the
[app.Resources()](https://godoc.org/github.com/murlokswarm/app#Resources) func
is used to target the **.css** file.

When an app is packaged, resources directory location varies depending on the
platform. Using the `app.Resources()` function ensure that the right location
is targeted.