# Application menu
Context that displays a the application menu (MacOS)

## Table of Contents
1. [How to use?](#howtouse)
2. [Menu](#menu)
3. [Constraints](#constraints)
4. [Menuitem](#menuitem)
5. [Listen click event](#onclick)
6. [Selector](#selector)
7. [Shortcut](#shortcut)
8. [MacOS commonly used menu](#macos-menus)

<a name="howtouse"></a>
## How to use?
Unlike [windows](https://godoc.org/github.com/murlokswarm/app#Window), the app menu is already created within the app.
It can be accessed by [app.Menu](https://godoc.org/github.com/murlokswarm/app#Menu).
```go
func main() {
	app.OnLaunch = func() {
        // Creates the AppMainMenu component.
        appMenu := &AppMainMenu{} 

        // Mounts the AppMainMenu component into the application menu.
        app.Menu().Mount(appMenu) 
	}

	app.Run()
}
```
See the [AppMainMenu component implementation](https://github.com/murlokswarm/examples/blob/master/mac/hello/menu.go).

![hello](https://github.com/murlokswarm/app/wiki/assets/appmenu.png)

<a name="constraints"></a>
## Constraints
**Menus** are **not implemented on the top of a webview**. They use **native** elements. Because of that,
components to be mounted into a menu can only contain these tags:
- **menu**
- **menuitem**
- **Components** composed only with **menu**s and **menuitem**s

<a name="menu"></a>
## Menu
Represents a container of **menuitem**s.

Attributes:
- **label** - *string*

```html
<menu label="My menu"></menu>
```

**Menus** can have another **menu**s or **menuitem**s as children.
```html
<menu label="Menu">
    <menu label="Sub menu">
        <menuitem label="item" />
    </menu>
</menu>
```

<a name="menuitem"></a>
## Menuitem
Represents a menu item.

Attributes:
- **label** - *string*
- **icon** - *path relative to [resources](https://github.com/murlokswarm/app/wiki/Resources) directory* - **.png** and **.jpg** supported
- **shortcut** - *[key combinations](https://github.com/murlokswarm/app/wiki/Keyboard-Shortcut)*
- **disabled** - *true | false*
- **separator** - *true | false* - put a separator under the item
- **onclick** - *component handler name*
- **selector** - *[Apple selector](https://github.com/murlokswarm/app/wiki/Selector)*

**Menuitems** must be declared **within** a **menu**. They **can't have children**.

```html
<menu label="Menu">
    <menuitem label="Item"
              icon="icon.png"
              disabled="false"
              separator="true" />
</menu>
```

<a name="onclick"></a>
## Listen click event

Click events can be listened by setting a **onclick menuitem attribute**.

```go
type MenuComponent struct {
}

func (m *MenuComponent) Render() string {
	return `
<menu label="Menu">
    <menuitem label="Hello!" _onclick="OnHelloClick" />
</menu>
    `
}

func (m *MenuComponent) OnHelloClick() {
	fmt.Println("Hello!")
}
 
```

Don't forget to prefix **onclick** attribute with ```"_"``` 
to target the ```func (m *MenuComponent) OnHelloClick()``` method.

```html
<menuitem label="Hello!" _onclick="OnHelloClick" />
```

<a name="selector"></a>
## Selector
On Apple devices, the **selector** attribute can call some native behaviors.
Here is an example of a menuitem that closes the current window:

```go
type MenuComponent struct {
}

func (m *MenuComponent) Render() string {
	return `
<menu label="Menu">
    <menuitem label="Close" selector="performClose:" shortcut="meta+w" />
</menu>
    `
}
```

Note that setting **selector overrides onclick**.

[List of commonly used selectors](https://github.com/murlokswarm/app/wiki/Selector).

<a name="shortcut"></a>
## Shortcut
Shortcuts can be set by the **shortcut** attribute.
The value must be a concatenation of keys separated by a ```"+"```.

```html
<menuitem label="Close" selector="performClose:" shortcut="meta+w" />
```

Key modifiers:
- **meta** - *command or windows key*
- **ctrl** - *control key*
- **alt** - *alt key*
- **shift** -  *shift key*
- **fn** - *function key*

Examples:
- ```meta+c```
- ```meta+v```
- ```meta+shift+z```
- ```ctrl+c```
- ```ctrl+v```

<a name="macos-menus"></a>
## MacOS commonly used menu
### App main menu
Label | Selector | Shortcut
--- | --- | ---
About | orderFrontStandardAboutPanel: |
Preferences… | | meta+,
Hide | hide: | meta+h
Hide Others | hideOtherApplications: | meta+alt+h
Show All | unhideAllApplications: |
Quit | terminate: | meta+q

### File menu
Name | Selector | Shortcut
--- | --- | ---
New |  | meta+n
Open… | | meta+o
Save… |  | meta+s
Save As… |  | meta+shift+s
Print… | print: | meta+p

### Edit menu
Name | Selector | Shortcut
--- | --- | ---
Undo | undo: | meta+z
Redo | redo: | meta+shift+z
Cut | cut: | meta+x
Copy | copy: | meta+c
Paste | paste: | meta+v
Paste and Match Style | pasteAsPlainText: | shift+alt+meta+v
Delete | delete: |
Select All | selectAll: | meta+a 

### Window menu
Name | Selector | Shortcut
--- | --- | ---
Minimize | performMiniaturize: | meta+m
Zoom | performZoom: | 
Bring All to Front | arrangeInFront: |

### Help menu
Name | Selector | Shortcut
--- | --- | ---
Help | showHelp: | meta+m