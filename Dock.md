# Dock
Displays the dock menu (MacOS).

## How to use?
Unlike [windows](https://godoc.org/github.com/murlokswarm/app#Window), the dock is already created within the app.
It can be accessed by [app.Dock](https://godoc.org/github.com/murlokswarm/app#Dock).
```go
func main() {
	app.OnLaunch = func() {
        // Creates the AppMainMenu component.
        appMenu := &AppMainMenu{} 

        // Mounts the AppMainMenu component into the dock.
        app.Dock().Mount(appMenu) 
	}

	app.Run()
}
```
See the [AppMainMenu component implementation](https://github.com/murlokswarm/examples/blob/master/mac/hello/menu.go).

![image](https://github.com/murlokswarm/app/wiki/assets/dock.png)

## More
**Contexts menus** follow the same rules that apply to the 
[applicaton menu](https://github.com/murlokswarm/app/wiki/Menu-Bar).