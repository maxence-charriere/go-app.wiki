## Table of Contents

- [Description](#description)
- [HTML elements](#html-elements)
  - [Create](#create)
  - [Attributes](#attributes)
  - [Style](#style)
  - [Event handlers](#event-handlers)
  - [Standard elements](#standard-elements)
  - [Self closing elements](#self-closing-elements)
  - [Text](#Text)
  - [Raw elements](#raw-elements)
- [Components](#components)
- [If/Else](#if/else)
- [Range](#range)
  - [Slice](#slice)
  - [Map](#map)

## Description

Writing components requires to describe how the UI looks like.

In the previous version of this package, this was done by writing HTML code as templated strings where Go code was called by hidden mechanisms.

While it was working well, it had some drawback related to HTML written in Go strings:

- No linter
- No code format
- No code editor auto-complete

The result was that it was easy to make mistakes when writing HTML.

The **app** package now provides interfaces and functions based on HTML elements. By using a chaining mechanism and the Go syntax, writing a UI is now done in a declarative fashion, without using another language.

Here is an example that describes a title and its text:

```go
    ui := app.Div().Body(
        app.H1().
            Class("title").
            Body(
                app.Text("Build a GUI with Go"),
            ),
        app.P().
            Class("text").
            Body(
                app.Text("Just because Go and this package are really awesome!"),
            ),
    )
```

## HTML elements

The app package provides an interface for each standard HTML element.

Here is a simplified version of the interface for a [\<div>](https://pkg.go.dev/github.com/maxence-charriere/app/pkg/app#HTMLDiv):

```go
type HTMLDiv interface {
    // Attributes:
    Body(nodes ...Node) HTMLDiv
    Class(v string) HTMLDiv
    ID(v string) HTMLDiv
    Style(k, v string) HTMLDiv

    // Event handlers:
    OnClick(h EventHandler) HTMLDiv
    OnKeyPress(h EventHandler) HTMLDiv
    OnMouseOver(h EventHandler) HTMLDiv
}
```

### Create

An HTML element can be created by calling a function named after its name:

```go
div := app.Div()
```

### Attributes

Element interfaces provide methods to set its attributes:

```go
div := app.Div().Class("my-class")
```

Multiple attributes can be set by using the chaining mechanism:

```go
div := app.Div().
    ID("id-name").
    Class("class-name")
```

### Style

Style is an attribute that sets the element style with CSS. It is set by calling the `Style()` method with a CSS property name and value.

```go
div := app.Div().Style("width", "400px")
```

Multiple styles can be set by calling the `Style()` method successively:

```go
div := app.Div().
    Style("width", "400px").
    Style("height", "200px").
    Style("background-color", "deepskyblue")
```

### Event handlers

[Event handlers](https://pkg.go.dev/github.com/maxence-charriere/app/pkg/app#EventHandler) are functions that are called when an HTML event occurs. They must have the following signature:

```go
func(src app.Value, e app.Event)
```

Like attributes, element interfaces provide methods to attach event handlers the events it generates:

```go
onClick := func(src app.Value, e app.Event) {
    fmt.Println("onClick is called")
}

div := app.Div().OnClick(onClick)
```

Note that [app.Value](https://pkg.go.dev/github.com/maxence-charriere/app/pkg/app#Value) and [app.Event](https://pkg.go.dev/github.com/maxence-charriere/app/pkg/app#Event) are JavaScript objects wrapped in Go interfaces. See the [JS Values topic](JS-Values) to know more about it.

### Standard elements

Standard elements are elements that can contain other elements. To do so they provide the `Body()` method which takes other elements as parameters:

```go
div := app.Div().Body(
    app.H1().Body(
        app.Text("Title"),
    ),
    app.P().Body(
        app.Text("Content"),
    ),
)
```

### Self closing elements

Self-closing elements are elements that cannot contain other elements.

```go
img := app.Img().Src("/myImage.png")
br := app.Br()
```

### Text

Text represents simple HTML text. It is created by calling the [app.Text()](https://pkg.go.dev/github.com/maxence-charriere/app/pkg/app#Text) function:

```go
text := app.Text("hello world")
```

### Raw elements

There is some case where some raw HTML code might be required. It can be done by using the [app.Raw()](https://pkg.go.dev/github.com/maxence-charriere/app/pkg/app#Raw) function with HTML code as argument:

```go
svg := app.Raw(`
<svg width="100" height="100">
    <circle cx="50" cy="50" r="40" stroke="green" stroke-width="4" fill="yellow" />
</svg>
`)
```

Be aware that using this function is unsafe since there is no check on HTML construct or format.

## Components

## If/Else

## Range

### Slice

### Map
