# Context Menu
Displays a context menu on the current window.

## How to use?
```go 
// Creates the AppMainMenu component.
appMenu := &AppMainMenu{} 

// Creates the context menu.
menu := app.NewContextMenu()

// Mounts the AppMainMenu component into the context menu.
menu.Mount(appMenu)
```
See the [AppMainMenu component implementation](https://github.com/murlokswarm/examples/blob/master/mac/hello/menu.go).

![image](https://github.com/murlokswarm/app/wiki/assets/ctx-menu.png)

## More
**Contexts menus** follow the same rules that apply to the 
[applicaton menu](https://github.com/murlokswarm/app/wiki/Menu-Bar).