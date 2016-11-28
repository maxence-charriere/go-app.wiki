# Component

Represents a graphic element.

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
	Field int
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
- **Struct must contain** at least **one field**
(Go uses the same memory address for all instances of a struct without field, which false the internal component register).
- **Methods** must be implemented as **pointer methods**.
- **One tag** at the **root** level.
- **HTML tags** must be in **lowercase**.

Once the component get its implementation, it must be [registered](https://godoc.org/github.com/murlokswarm/app#RegisterComponent).

```go
func init() {
	app.RegisterComponent(&Component{})
}
```

## Render
Render method describes what to display.

Can be standard HTML5.

```go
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

## Event handlers
Sometime, there is a need to responds to some html events.
Eg, detect and perform an action when an input value changes.
This can be done by prefixing a HTML attribute event by ```"_"```.

```go
type Component struct {
	Field int
}

func (c *Component) Render() string {
	return `
<div>
    <input type="text" _onchange="OnInputChange" />
</div>
    `
}
```

Then the Golang handler must be implemented.
It have to be a component method.

```go
func (c *Component) OnInputChange(a app.ChangeArg) {
	fmt.Println(a.Value)
}
```

It can take a maximum of 1 argument. Usually one of these structs:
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

## Composition
Components are good to represent parts of the UI. What if you need to represent a complex interface without put all the code into a big single component?
Composition can addresses that.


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

## Mounter

## Dismounter

