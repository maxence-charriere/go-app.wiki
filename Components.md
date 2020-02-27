## Table of Contents

- [Description](#description)
- [Create](#create)
- [Customize](#customize)
- [Update](#update)
- [Composing Components](#composing-components)
- [Lifecycle](#lifecycle)
  - [OnMount](#onmount)
  - [OnNav](#onnav)
  - [OnDismount](#ondismount)

## Description

Components are structs that let you split the UI into independent and reusable pieces.

Here is a component example that shows a hello world:

```go
type hello struct {
    app.Compo
    name string
}

func (h *hello) Render() app.UI {
    return app.Div().Body(
        app.H1().Body(
            app.Text("Hello "),
            app.Text(h.name),
        ),
        app.Input().
            Value(h.name).
            OnChange(h.OnInputChange),
    )
}

func (h *hello) OnInputChange(src app.Value, e app.Event) {
    h.name = src.Get("value").String()
    h.Update()
}
```

## Create

Creating a component is done by embedding [app.Compo](https://pkg.go.dev/github.com/maxence-charriere/go-app/pkg/app#Compo) into a struct:

```go
type hello struct {
    app.Compo   // <-- The base component implementation
    name string
}
```

## Customize

Once created, the next thing to do is define the component appearance. This is done by implementing the `Render()` method:

```go
func (h *hello) Render() app.UI {
    return app.Div().Body(
        app.H1().Body(
            app.Text("Hello "),
            app.Text(h.name),
        ),
        app.Input().
            Value(h.name).
            OnChange(h.OnInputChange),
    )
}
```

It returns an [app.UI](https://pkg.go.dev/github.com/maxence-charriere/go-app/pkg/app#UI) element that can be either an [HTML element](Declarative-Syntax#html-elements) or another component.

See the [Declarative Syntax](Declarative-Syntax) topic to get more info about how to shape a component.

## Update

The `Render()` method defines the component appearance.

In the hello world example above, the rendering uses the `name` component field to define the title and the input default value.

It also set up an event handler that is called when the input change:

```go
func (h *hello) OnInputChange(src app.Value, e app.Event) {
    h.name = src.Get("value").String()
    h.Update()
}
```

At each change, the input value is assigned to the component `name` field.

The way to tell the browser that the component appearance has to be updated is by calling the [Compo.Update()](https://pkg.go.dev/github.com/maxence-charriere/go-app/pkg/app#Compo.Update) method:

```go
h.Update()
```

Under the hood, the update method creates a new state that is compared to the current one. It then performs a diff and updates only the HTML nodes where differences are found.

## Composing Components

Components can refer to other components in their `Render()` method.

Here is an example that shows `"Foo, Bar!"` by using a component that embeds another one:

```go
// foo component
type foo struct {
    app.Compo
}

func (f *foo) Render() app.UI {
    return app.P().Body(
        app.Text("Foo, "),
        &bar{},            // <-- Embeds the bar component
    )
}

// bar component
type bar struct {
    app.Compo
}

func (b *bar) Render() app.UI {
    return app.Text("Bar!")
}

```

## Lifecycle

### OnMount

### OnNav

### OnDismount
