## Table of Contents

- [Description](#description)
- [HTML elements](#html-elements)
- [Components](#components)
- [Raw elements](#raw-elements)
- [If/Else](#if/else)
- [Range](#range)
  - [Slice](#slice)
  - [Map](#map)

## Description

Writing components involves describing how the UI it represents looks like.

In the previous version of this package or other libraries like React, this is done by writing HTML code where some Go or JavaScript is injected in the middle.

While it works very well with React/JSX, the previous version was using templated HTML strings, which prevents the use of HTML linter, formatter or editor auto-complete. The result was that it was easy to make mistakes when writing HTML.

**app** now uses only Go to describe a GUI, by providing functions and interfaces based on HTML elements.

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

## Components

## Raw elements

## If/Else

## Range

### Slice

### Map
