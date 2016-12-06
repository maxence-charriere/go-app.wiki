

# Context Menu
Displays a context menu on the current window.

## How to use?
```go 
menu := app.NewContextMenu()
menu.Mount(&AppMainMenu{})
```
See the [AppMainMenu component implementation](https://github.com/murlokswarm/examples/blob/master/mac/hello/menu.go).

![image](https://github.com/murlokswarm/app/wiki/assets/ctx-menu.png)

## More
See the [Applicaton menu](https://github.com/murlokswarm/app/wiki/App-Menu) 
for more informations about contexts of type menu.