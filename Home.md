![app](https://github.com/murlokswarm/app/wiki/assets/logo.png)
===
Package to build multiplatform apps with Go, HTML and CSS.

## Table of Contents

1. [How it works?](#howto)
	- [Components](#compo)
	- [Contexts](#ctx)
	- [Example](#example)
2. [Package structure](#package)
3. [Resources](#resources)
	- [In HTML markup](#reshtml)
	- [In Go code](#resgo)
	- [CSS](#css)
	- [Sass](#sass)
	- [Javascript](#js)
4. [Packagers](#pack)

<a name="howto"></a>
## How it works?
The idea is to write [components](https://github.com/murlokswarm/app/wiki/Component) 
which describe UI and **mount** them into contexts like a 
[window](https://github.com/murlokswarm/app/wiki/Window).

![app](https://github.com/murlokswarm/app/wiki/assets/compo-ctx.png)

<a name="compo"></a>
### Components
A [component](https://github.com/murlokswarm/app/wiki/Component) is a struct that represents a graphic element.
It implements the [app.Componer](https://godoc.org/github.com/murlokswarm/app#Componer) interface.
```go
type Componer interface {
	Render() string
}
```

The Render method returns an HTML markup that describes the graphic interface.
**Components** are **displayed** by being **mounted into contexts**.

See [how to implement a component](https://github.com/murlokswarm/app/wiki/Component).

<a name="ctx"></a>
### Contexts
Contexts are application elements which display graphical user interface.
They can be a [window](https://github.com/murlokswarm/app/wiki/Window),
a [menu](https://github.com/murlokswarm/app/wiki/App-Menu), 
a [dock](https://github.com/murlokswarm/app/wiki/Dock), etc...

They implement the interface [app.Contexter](https://godoc.org/github.com/murlokswarm/app#Contexter)
which defines their available interactions.

<a name="example"></a>
### Example
```go
// Component.
type Hello struct {
}

func (h *Hello) Render() string {
	return `<div>Hello World</div>`
}

// Create a window and mounts the Hello Component.
func main() {
	app.OnLaunch = func() {
		win := app.NewWindow(app.Window{
			Title:          "Hello World",
			Width:          1280,
			Height:         720,
		})

		hello := &Hello{}
		win.Mount(hello)
	}

	app.Run()
}
```

<a name="package"></a>
## Package structure
Packages creating executables should have this structure:
```
package/            # Your package.
    resources/      # Root for resources.
        css/        # All the .css files.
        scss/       # All the .scss files (optional).
        js/         # All the .js files (optional).
    main.go         # Your main.
    *.go            # Other .go files.
```

<a name="resources"></a>
## Resources
All app resources, css, images, etc... should be located into the **resources** directory.

<a name="reshtml"></a>
### In HTML markup
Filenames are **relative** to the **resources** directory.
```go
type ProfilePicture struct {
}

func (p *ProfilePicture) Render() string {
    return `
<div>
    <img src="profile-pictures/myimage.png" />
</div>
    `
}
```
**myimage.png** location would be
```[your package]/resources/profile-pictures/myimage.png```

<a name="resgo"></a>
### In Go code
Unlike in HTML, **resources** directory is not the root directory by default.
It should be accessed by [app.Resources](https://godoc.org/github.com/murlokswarm/app#Resources).
```go
app.Resources()                          // The resources dir.
app.Resources().Path()                   // The path of the resources dir.
app.Resources().Join("css", "hello.css") // Will append the args to the resources dir.
                                         //   -> [your package]/resources/css/hello.css
```
The reason of this is that when ```go build``` is called within the package in development, 
executable and **resources** directory will be in the same location.
```
[your package]/[exec]
[your package]/resources
```

When an app will be packaged, the **resources** directory might be in another location.
It is the case on MacOS:
```
[app name].app/Contents/MacOS/[exec] # The exec location.
[app name].app/Contents/Resources    # The resources location.
```
```app.Resources()``` allows to deal with the location of the resources 
directory without you getting worries of its current location.

<a name="css"></a>
### CSS
**.css** files should be located in ```resources/css```.
They will be automatically included to the contexts with CSS support.
eg [windows](https://github.com/murlokswarm/app/wiki/Window).

<a name="sass"></a>
### Sass
**.scss** files should be located in ```resources/scss```.

Require to install [Sass](http://sass-lang.com/install).

Then use a **packager** like [macpack](https://github.com/murlokswarm/macpack) with the option **-sass**.
```
macpack -sass
```
This will launch [Sass](http://sass-lang.com/install) with --watch mode on 
```resources/scss``` with ```resources/css``` as target.
All the **.sass** file will be transpiled to **.css** when modifications occurs.

<a name="js"></a>
### Javascript
**.js** files should be located in ```resources/js```.
They will be automatically included to the contexts with Javascript support.
eg [windows](https://github.com/murlokswarm/app/wiki/Window).

Javascript should not be used. Nevertheless, it is allowed in case there is a
problem that this framework could not solve yet.

<a name="pack"></a>
## Packagers
Packagers are command line tools to build and package the app.
- MacOS: [macpack](https://github.com/murlokswarm/macpack)
- IOS: iospack - *Not implemented*
- Android: andropack - *Not implemented*
- Windows: winpack - *Not implemented*