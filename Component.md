Represents a graphic element.

# How to implement?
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
- **Struct must contain** at least **one field**
(Go uses the same memory address for all instances of a struct without field, which false the internal component register).
- **Methods** must be implemented as **pointer methods**.
- A **single tag** at the component **root** level.

Once the component get its implementation, it must be [registered](https://godoc.org/github.com/murlokswarm/app#RegisterComponent).

```go
func init() {
	app.RegisterComponent(&Component{})
}
```

# Render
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

The **Names** field is a slice of string which means that every elements in the range statement are a **string**.
Here we use **html** to escape HTML special characters in order to avoid code injection.
**html** func should be always used when using a string inside the template.

# Event handlers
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

func (c *Component) OnInputChange(a app.ChangeArg) {
	fmt.Println(a.Value)
}
```

# Composition

# Mounter

# Dismounter

