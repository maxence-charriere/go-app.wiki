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
[app.Componer](https://godoc.org/github.com/murlokswarm/app#Componer) interface.

```go
type Componer interface {
    Render() string
}
```


```go
type Component struct {
}

func (c *Component) Render() string {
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
- **HTML tags** must be in **lowercase**.

Once the component get its implementation, it must be [registered](https://godoc.org/github.com/murlokswarm/app#RegisterComponent).

```go
func init() {
	app.RegisterComponent(&Component{})
}
```

<a name="render"></a>
## Render
Render method describes what to display.

Can be standard HTML5.

```go
type Component struct {
}

func (c *Component) Render() string {
	return `<p>Hi, I'm a Murlok!</p>`
}
```

Can be templated following the rules of [text/template](https://golang.org/pkg/text/template).

```go
type Component struct {
	Field int
	Names []string
}

func (c *Component) Render() string {
	return `
<div>
    My field is equal to {{.Field}}

    {{if eq .Field 42}}Woaaaaa, Magic number!{{end}}

    <ul>
        {{range .Names}}
            <li>{{html .}}</li>
        {{end}}
    </ul>
</div>
    `
}
```

Note the use of **html** func inside the ```li``` markup. 

```html
<ul>
    {{range .Names}}
        <li>{{html .}}</li>
    {{end}}
</ul>
```

The ```Names``` field is a slice of string which means that every elements in the range statement are a **string**.
Here we use **html** to escape HTML special characters in order to avoid code injection.
**html** func should be always used when using a string inside the template.

<a name="eventhandlers"></a>
## Event handlers
Sometime, there is a need to responds to some HTML events.
Eg, detect and perform an action when an input value changes.
This can be done by setting the value of a HTML event by the name of a 
component method.

```go
type Component struct {
}

func (c *Component) Render() string {
	return `
<div>
    <input type="text" onchange="OnInputChange" />
</div>
    `
}
```

Here, the standard ```onchange``` event is set with the value ```OnInputChange```.

```html
<input type="text" onchange="OnInputChange" />
```

```OnInputChange``` is implemented as a method of ```Component```

```go
func (c *Component) OnInputChange(a app.ChangeArg) {
	fmt.Println(a.Value)
}
```

It will be called every time that the input value is changed.

Event handlers can take a maximum of 1 argument. Usually one of these structs:
- [app.ChangeArg](https://godoc.org/github.com/murlokswarm/app#ChangeArg) for **onchange** event.
- [app.KeyboardArg](https://godoc.org/github.com/murlokswarm/app#KeyboardArg) for keyboard related events:
    - onkeydown
    - onkeypress
    - onkeyup
- [app.MouseArg](https://godoc.org/github.com/murlokswarm/app#MouseArg) for mouse related events:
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
- [app.WheelArg](https://godoc.org/github.com/murlokswarm/app#WheelArg) for **onmousewheel** event.

<a name="updaterendering"></a>
## Update rendering
When using text/template in Render, the apperance of the component will be different depending of the values of its fields.

A component is rendered when it is mounted in a context. What if one of its field is modified after being mounted?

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
    <input type="text" onchange="OnInputChange" />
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
        <World Name="{{html .Name}}" />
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
        {{html .Name}}
    {{else}}
        World
    {{end}}
</span>
    `
}

func init() {
	app.RegisterComponent(&Hello{})
	app.RegisterComponent(&World{})
}

```

Components are declared by writting their name type as a HTML tag.

```html
<World />
```

The markup recognize them as component by their first letter capitalized
(This is the reason why components must be exported).

Their fields can be set by declaring them as attributes.

```html
<World Name="{{html .Name}}" />
```

We saw sooner that a component must be registered.

```go
app.RegisterComponent(&Hello{})
app.RegisterComponent(&World{})
```

The reason of this is to specify to the markup engine which component to instantiate when 
it find its declaration inside the markup.

<a name="mounter"></a>
## Mounter
A component is defined as **mounted** when **it appears for the first time into a context**.

Sometime, there is a need to perform some operation like a initialization or a
 [flux](https://github.com/murlokswarm/flux) store registration.
These can be done by implementing the [app.Mounter](https://godoc.org/github.com/murlokswarm/app#Mounter) interface.

```go
type Mounter interface {
    OnMount()
}
```

```go
type Component struct {
	Name string
}

func (c *Component) Render() string {
	return `<div>Hello, I'm {{html .Name}}</div>`
}

func (c *Component) OnMount() {
	// Do some stuff.
}
```
OnMount is called when the component is mounted.

Here is another example that shows when OnMount is called:
```go
type Foo struct {
    DisplayBar bool
}

(c *Foo) OnMount() {
    fmt.Println("Foo is mounted")
}

(c *Foo) Render() string {
    return `
<div>
    {{if . DisplayBar}}
    <Bar />
    {{else}}
    <p>Bar</p>
    {{end}}
</div>
    `
}

type Bar struct {
}

(c *Bar) OnMount() {
    fmt.Println("Bar is mounted")
}

(c *Bar) Render() string {
    return `<p>Bar</p>`
}
```
```go
foo := &Foo{}
win := app.NewWindow(app.Window{
			Title:          "Foo",
			Width:          1280,
			Height:         720,
		})

win.Mount(foo)          // foo.OnMount is called.
                        //      -> Because foo.DisplayBar is false, no bar component
                        //         is present or mounted at this point.
foo.DisplayBar = true   // Modification of foo.
app.Render(foo)         // Rendering of foo. 
                        //      -> a new sub component of type Bar appears.
                        //      -> Bar is mounted.
                        //      -> Bar.OnMount is called.
```

<a name="dismounter"></a>
## Dismounter
A component is defined as dismounted when it is taken out of a context.

You may want to perform some final operations when it happens.
These can be done by implementing the [Dismounter](https://godoc.org/github.com/murlokswarm/app#Dismounter) interface.

```go
type Dismounter interface {
    OnDismount()
}
```

```go
type Component struct {
	Name string
}

func (c *Component) Render() string {
	return `<div>Hello, I'm {{html .Name}}</div>`
}

func (c *Component) OnDismount() {
	// Do some stuff.
}
```

OnDismount will be called when the component is dismounted.
