# Component

Represents a graphic element.

## Table of Contents
1. [How to implement?](#howtoimpl)
2. [Render](#render)
3. [Event handlers](#eventhandlers)
4. [Update rendering](#updaterendering)
5. [Composition](#composition)
6. [Mounter](#mounter)
7. [Dismounter](#dismounter)

<a name="howtoimpl"></a>

## How to implement?
A component must be implemented as a struct which sastisfies the
[app.Component](https://godoc.org/github.com/murlokswarm/app#Component) interface.

```go
type Component interface {
    Render() string
}
```


```go
type MyComponent struct {
}

func (c *MyComponent) Render() string {
	return `
<div>
    <!-- Other HTML markup -->
</div>
    `
}
```

Implementation should follow these rules:
- Must be **exported** (not private).
- **Methods** have to be implemented on a pointer type.
- **One tag** at the **root** level.

Once the component get its implementation, it must be [imported](https://godoc.org/github.com/murlokswarm/app#Import).

```go
func init() {
	app.Import(&MyComponent{})
}
```

<a name="render"></a>
## Render
Render method describes what to display.

Must be standard HTML5.

```go
type MyComponent struct {
}

func (c *MyComponent) Render() string {
	return `<p>Hi, I'm a Go app!</p>`
}
```

Can be templated following the rules of [text/template](https://golang.org/pkg/text/template).

```go
type MyComponent struct {
	Field int
	Names []string
}

func (c *MyComponent) Render() string {
	return `
<div>
    My field is equal to {{.Field}}

    {{if eq .Field 42}}Woaaaaa, Magic number!{{end}}

    <ul>
        {{range .Names}}
            <li>{{.}}</li>
        {{end}}
    </ul>
</div>
    `
}
```

<a name="eventhandlers"></a>
## Event handlers
Sometime, there is a need to responds to some HTML events.
Eg, detect and perform an action when an input value changes.
This can be done by setting the value of a HTML event by the name of a 
component method.

```go
type MyComponent struct {
}

func (c *MyComponent) Render() string {
	return `
<div>
    <input type="text" onchange="OnInputChange">
</div>
    `
}
```

Here, the standard ```onchange``` event is set with the value ```OnInputChange```.

```html
<input type="text" onchange="OnInputChange">
```

```OnInputChange``` is implemented as a method of ```MyComponent```

```go
func (c *MyComponent) OnInputChange(v string) {
	fmt.Println(v)
}
```

It will be called every time that the input value is changed.

Event handlers can take a maximum of 1 argument. Usually one of these:
- ```string``` for **onchange** event.
- [app.KeyboardEvent](https://godoc.org/github.com/murlokswarm/app#KeyboardEvent) for keyboard related events:
    - onkeydown
    - onkeypress
    - onkeyup
- [app.MouseEvent](https://godoc.org/github.com/murlokswarm/app#MouseEvent) for mouse related events:
    - onclick 
    - oncontextmenu 
    - ondblclick 
    - onmousedown 
    - onmouseenter 
    - onmouseleave 
    - onmousemove 
    - onmouseover 
    - onmouseout 
    - onmouseup 
    - ondrag 
    - ondragend 
    - ondragenter 
    - ondragleave 
    - ondragover 
    - ondragstart 
    - ondrop
- [app.WheelEvent](https://godoc.org/github.com/murlokswarm/app#WheelEvent) for **onmousewheel** event.

<a name="updaterendering"></a>

## Update rendering
When using text/template in Render, the apperance of the component will be different depending of the values of its fields.

```go
type Hello struct {
	Name string
}

func (h *Hello) Render() string {
	return `
<div>
    <h1>
        Hello, 
        <span>{{html .Name}}</span>
    </h1>
    <input type="text" onchange="OnInputChange">
</div>
    `
}

func (h *Hello) OnInputChange(a app.ChangeArg) {
	h.Name = a.Value
	app.Render(h)
}
```

Here, the ```Name``` field is modified when the input value changes.
Calling [app.Render](https://godoc.org/github.com/murlokswarm/app#Render) triggers a re-rendering of the component.

<a name="composition"></a>
## Composition
Components are good to represent parts of the UI. What if you need to represent a complex interface without put all the code into a big single component?
Composition can address that.


Here is a Hello World example composed with 2 components.

```go
type Hello struct {
	Name string
}

func (h *Hello) Render() string {
	return `
<div>
    <h1>
        Hello,
        <World name="{{.Name}}">
    </h1>
</div>
    `
}

type World struct {
	Name string
}

func (w *World) Render() string {
	return `
<span>
    {{if .Name}}
        {{.Name}}
    {{else}}
        World
    {{end}}
</span>
    `
}

func init() {
	app.Import(&Hello{})
	app.Import(&World{})
}

```

Components are declared by writting their name type as a HTML tag.

```html
<World>
```

Component names must be different than standard HTML tag names.
Their fields can be set by declaring them as attributes.

```html
<World name="{{html .Name}}">
```

Components must be imported.

```go
app.Import(&Hello{})
app.Import(&World{})
```

The reason of this is to specify to the markup engine which component to instantiate when 
it find its declaration inside the markup.

<a name="mounter"></a>

## Mounter
A component is defined as **mounted** when **it appears for the first time into an element**.

Sometime, there is a need to perform some operation like a initializations.
These can be done by implementing the [app.Mounter](https://godoc.org/github.com/murlokswarm/app#Mounter) interface.

```go
type Mounter interface {
    OnMount()
}
```

```go
type MyComponent struct {
	Name string
}

func (c *MyComponent) Render() string {
	return `<div>Hello, I'm {{.Name}}</div>`
}

func (c *MyComponent) OnMount() {
	// Do some stuff.
}
```
OnMount is called when the component is mounted.

<a name="dismounter"></a>

## Dismounter
A component is defined as dismounted when it is taken out of an element.

You may want to perform some final operations when it happens.
These can be done by implementing the [Dismounter](https://godoc.org/github.com/murlokswarm/app#Dismounter) interface.

```go
type Dismounter interface {
    OnDismount()
}
```

```go
type MyComponent struct {
	Name string
}

func (c *MyComponent) Render() string {
	return `<div>Hello, I'm {{html .Name}}</div>`
}

func (c *MyComponent) OnDismount() {
	// Do some stuff.
}
```

OnDismount will be called when the component is dismounted.
