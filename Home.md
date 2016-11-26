![app](https://github.com/murlokswarm/app/blob/master/resources/logo/mur_logo-alt2-gris-small.png)
===
Package to build multiplatform apps with Go, HTML and CSS.

# How it works?
Murlok is built on these 2 notions: contexts and components.

## Contexts
[Contexts](https://godoc.org/github.com/murlokswarm/app#Contexter) are app parts that contains graphic elements. 
Can be [windows](https://github.com/murlokswarm/app/wiki/Window),
[menus](https://github.com/murlokswarm/app/wiki/App-Menu), 
[dock](https://github.com/murlokswarm/app/wiki/Dock), etc... 
They implement the interface app.Contexter that defines their available operations.

```go
type Contexter interface {
	// Mounts the component and renders it in the context.
	Mount(c Componer)

	// If applicable, returns the position of the context.
	Position() (x float64, y float64)

	// If applicable, moves the context.
	Move(x float64, y float64)

	// If applicable, returns the size of the context.
	Size() (width float64, height float64)

	// If applicable, resizes the context.
	Resize(width float64, height float64)

	// If applicable, set the icon targeted by path.
	SetIcon(path string)

	// If applicable, set the badge with v.
	SetBadge(v interface{})

	// If applicable, closes the context.
	Close()

    // ...
}
```

## Components
[Components](https://github.com/murlokswarm/app/wiki/Component) are what you write to build graphic elements. It is a Go stucture that satisfy the 
[app.Componer](https://godoc.org/github.com/murlokswarm/app#Componer) interface.
It embeds HTML markup to describes a graphic element.
It can also contains other components, and defines the view logic.

```go 
type Componer interface {
	Render() string
}
```


## How they interact?
![app](https://github.com/murlokswarm/app/blob/master/resources/schema/compo-context.png)
To be completed.
