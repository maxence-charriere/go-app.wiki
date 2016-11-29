# Window
Context that displays a window. 

## Table of Contents
1. [How to use?](#howtouse)
2. [Properties](#properties)
3. [Mount](#mount)
4. [Context operations](#contextoperations)
5. [Events](#events)
6. [Background color](#bgcolor)
7. [Vibrancy](#vibrancy) (MacOS)

<a name="howtouse"></a>
## How to use?
Windows are creates by calling [app.NewWindow](https://godoc.org/github.com/murlokswarm/app#NewWindow).
```go 
func NewWindow(w Window) (ctx Contexter)
```

Here is how to create a window with a size of 1280x720:

```go
win := app.NewWindow(app.Window{
		Width:  1280,
		Height: 720,
	})
```



[app.NewWindow](https://godoc.org/github.com/murlokswarm/app#NewWindow) take an 
[app.Window](https://godoc.org/github.com/murlokswarm/app#Window) struct as parameter, which embeds the properties of the window.

<a name="properties"></a>
## Properties

```go
type Window struct {
	Title           string
	Lang            string
	X               float64
	Y               float64
	Width           float64
	Height          float64
	BackgroundColor string
	Vibrancy        Vibrancy
	Borderless      bool
	FixedSize       bool
	CloseHidden     bool
	MinimizeHidden  bool
	TitlebarHidden  bool

    // Event handlers.
	OnMinimize       func()
	OnDeminimize     func()
	OnFullScreen     func()
	OnExitFullScreen func()
	OnMove           func(x float64, y float64)
	OnResize         func(width float64, height float64)
	OnFocus          func()
	OnBlur           func()
	OnClose          func() bool
}
```

<a name="mount"></a>
## Mount
Mount mounts a component inside a window.
Components **can include any standard HTML5 tags**.

```go
func main() {
	app.OnLaunch = func() {
		win := app.NewWindow(app.Window{
			Title:          "Hello World",
			Width:          1280,
			Height:         720,
			TitlebarHidden: true,
		})

		hello := &Hello{} // Creates a hello component.
		win.Mount(hello)  // Mounts the hello component into the window context.
	}

	app.Run()
}
```

See the [full example](https://github.com/murlokswarm/examples/blob/master/mac/hello/main.go) for Hello component implementation.


![hello](https://github.com/murlokswarm/app/wiki/assets/hello.png)

<a name="contextoperations"></a>
## Context operations

Operation | MacOS | IOS | Android | Windows
--- | :---: | :---: | :---: | :---:
[Position() (x float64, y float64)](https://godoc.org/github.com/murlokswarm/app#Contexter) | ✓ | | |
[Move(x float64, y float64)](https://godoc.org/github.com/murlokswarm/app#Contexter) | ✓
[Size() (width float64, height float64)](https://godoc.org/github.com/murlokswarm/app#Contexter) | ✓ | | |
[Resize(width float64, height float64)](https://godoc.org/github.com/murlokswarm/app#Contexter) | ✓ | | |
[Close()](https://godoc.org/github.com/murlokswarm/app#Contexter) | ✓ | | |

<a name="events"></a>
## Events
In some situation, you may want to handle window events. 
You can do it by implementing a function and assign it to the corresponding event in 
[app.Window](https://godoc.org/github.com/murlokswarm/app#Window).

Here is an example of how to track a resize event:

```go
func main() {
	app.OnLaunch = func() {
		win := app.NewWindow(app.Window{
			Width:    1280,
			Height:   720,
			OnResize: OnWindowResize,
		})
	}

    app.Run()
}

func OnWindowResize(width float64, height float64) {
	fmt.Printf("Window size: %vx%v\n", width, height)
}
```


<a name="bgcolor"></a>
## Background color
Window UIs is based on a webview.
Set the background color could be done with CSS, but the time to load the webview may result in a white flash.

This is due to the window default background color which is white. In order to fix that, background color can be set in 
[app.Window](https://godoc.org/github.com/murlokswarm/app#Window):

```go
func main() {
	app.OnLaunch = func() {
		win := app.NewWindow(app.Window{
			Width:           1280,
			Height:          720,
			BackgroundColor: "#161616", // a dark grey color.
		})
	}

    app.Run()
}
```

The **BackgroundColor** field should be a string containing the color as a 
[hexadecimal RGB](https://en.wikipedia.org/wiki/Web_colors#Converting_RGB_to_hexadecimal) value.

<a name="vibrancy"></a>
## Vibrancy (MacOS)
With Mac OSX Yosemite, Apple introduced translucent effects.
Windows can use these effects as a background:

```go
func main() {
	app.OnLaunch = func() {
		win := app.NewWindow(app.Window{
			Width:    1280,
			Height:   720,
			Vibrancy: app.VibeDark,
		})
	}

    app.Run()
}
```

![VibeDark](https://github.com/murlokswarm/app/wiki/assets/win-vibe.png)

Here is the available [vibrancy values](https://godoc.org/github.com/murlokswarm/app#Vibrancy):
- [app.VibeNone](https://godoc.org/github.com/murlokswarm/app#Vibrancy) - *default / no vibrancy*
- [app.VibeLight](https://godoc.org/github.com/murlokswarm/app#Vibrancy)
- [app.VibeDark](https://godoc.org/github.com/murlokswarm/app#Vibrancy)
- [app.VibeTitlebar](https://godoc.org/github.com/murlokswarm/app#Vibrancy)
- [app.VibeSelection](https://godoc.org/github.com/murlokswarm/app#Vibrancy)
- [app.VibeMenu](https://godoc.org/github.com/murlokswarm/app#Vibrancy)
- [app.VibePopover](https://godoc.org/github.com/murlokswarm/app#Vibrancy)
- [app.VibeSidebar](https://godoc.org/github.com/murlokswarm/app#Vibrancy)
- [app.VibeMediumLight](https://godoc.org/github.com/murlokswarm/app#Vibrancy)
- [app.VibeUltraDark](https://godoc.org/github.com/murlokswarm/app#Vibrancy)

Set **Vibrancy** to another value than [app.VibeNone](https://godoc.org/github.com/murlokswarm/app#Vibrancy)
will **override** the [window background color*](#bgcolor).