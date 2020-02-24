## Table of Contents

- [Description](#description)
- [HTML elements](#html-elements)
  - [Self closing elements](#self-closing-elements)
  - [Standard elements](#standard-elements)
  - [Style](#style)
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

The **app** package now provides interfaces and functions based on HTML elements. By using a chaining mechanism and the Go syntax, writing a UI is now done in a declarative fashion and without using another language.

Here is an example that describes a title and its text:

```go
    ui := app.Div().Body(
        app.H1().
            Class("title").
            Body(
                app.Text("Build a GUI with Go"),
            ),
        app.P().
            Class("content").
            Body(
                app.Text("Just because Go and this package are really awesome!"),
            ),
    )
```

## HTML elements

### Self closing elements

### Standard elements

### Style

### Raw elements

## Components

## If/Else

## Range

### Slice

### Map
