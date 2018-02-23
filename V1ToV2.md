# Migrate v1 to v2
It have been a year since app package was released. Got a lot of feedbacks and 
couple of issues has been raised.

While trying to solve some issues, there is things I wanted to improve, add or 
change:
- Use of standard HTML in templates.
- Get rid of hidden imports.
- Improve code quality.
- Improve architecture to make multiplaform easier to implement.
- Centralize app related code into a  single package (drivers, markup).

It resulted in some breaking changes. Here is a guide about what to change in order to make your project work with the new version.

## Table of Contents
- [Components](#compo)
- [App](#app)
- [Window](#window)
- [Context menu](#ctx-menu)
- [Dock](#app)
- [Picker](#picker)


<a name="compo"></a>

## Components
Changes related to components:

- ```app.RegisterComponent``` becomes ```app.Import```

- **Components** are not loaded by ```Mount``` anymore. Use the component 
  name in ```Load```:

    ```go
    // v1.
    win.Mount(&Hello{})

    // v2
    win.Load("/Hello")
    ```

    If your component requires some field initializations,
    parameter can be passed as url query and be handled by satisfying the
    [app.Navigable](https://godoc.org/github.com/murlokswarm/app#Navigable) 
    interface.

    ```go
    win.Load("/Hello?name=Maxence")
    ```
    
    ```go
    func (h *Hello) OnNavigate(u *url.URL) {
	    h.Name := u.Query().Get("name")
        app.Render(h)
    }
    ```

- In ```Render```, **get rid of self closing tags** for **void elements**,
  **menuitem** and **component** tags:

    v1 (XML tag) | v2 (HTML5 tag)
    -- | --
    ```<Component />``` | ```<Component>```
    ```<br />``` | ```<br>```
    ```<img />``` | ```<img>```
    ```<input />``` | ```<input>```
    ```<menuitem />``` | ```<menuitem></menuitem>```
    ```<area />``` | ```<area>```
    ```<base />``` | ```<base>```
    ```<col />``` | ```<col>```
    ```<embed />``` | ```<embed>```
    ```<keygen />``` | ```<keygen>```
    ```<link />``` | ```<link>```
    ```<meta />``` | ```<meta>```
    ```<param />``` | ```<param>```
    ```<source />``` | ```<source>```
    ```<track />``` | ```<track>```

- Interface changes:
    
    interface (v1) | mehod (v1) | interface (v2) | method (v2)
    -- | -- | -- | --
    Hrefer | ```OnHref(URL *url.URL)``` | Navigable | ```OnNavigate(u *url.URL)```
    TemplateFuncMapper | ```FuncMaps() template.FuncMap``` | ComponentWithExtendedRender | ```Funcs() map[string]interface{}```

<a name="app"></a>

## App
Changes related to the app API:

- Get rid of 
    ```go
    import _ "github.com/murlokswarm/mac"
    ```

- ```app.Run()``` becomes ```app.Run(&mac.Driver{})```

- app event handlers are now in the driver:
    ```go
    // v1.
    app.OnLaunch = func() {}
    app.OnFocus = func() {}
    app.OnBlur = func() {}
    app.OnReopen = func() {}
    app.OnFilesOpen = func(filenames []string) {}
    app.OnURLOpen = func(URL url.URL) {}
    app.OnTerminate = func() bool { return true }
    app.OnFinalize = func() {}

    // v2.
    driver := &mac.Driver{
		OnRun:       func() {},
		OnFocus:     func() {},
		OnBlur:      func() {},
		OnReopen:    func(hasVisibleWindows bool) {},
		OnFilesOpen: func(filenames []string) {},
		OnURLOpen:   func(u *url.URL) {},
		OnQuit:      func() bool { return true },
		OnExit:      func() {},
	}
    ```

- Functions changes:

    app (v1) | app (v2)
    --| --
    ```func Resources() string``` | ```Resources(path ...string) string```
    ```func Storage() string``` | ```Storage(path ...string) string ```
    ```func MenuBar() (menu Contexter, ok bool)``` | ```func MenuBar() Menu```
    ```func Dock() (d Docker, ok bool)``` | ```func Dock() DockTile```
    ```var UIChan chan func()``` | ```func CallOnUIGoroutine(f func())```
    ```func RegisterComponent(c Componer)``` | ```func Import(c Component)```
    ```func NewWindow(w Window) Windower``` | ```func NewWindow(c WindowConfig) (Window, error)```
    ```func NewContextMenu() Contexter``` | ```func NewContextMenu(c MenuConfig) (Menu, error)```
    ```func NewFilePicker(p FilePicker) Elementer``` | ```func NewFilePanel(c FilePanelConfig) error ```
    ```func NewShare(s Share) Elementer``` | ```func NewShare(v interface{}) error```
    ```func Context(c Componer) Contexter``` | ```func ElementByComponent(c Component) (ElementWithComponent, error)```
    ```func Context(c Componer) Contexter```| ```func WindowByComponent(c Component) (Window, error)```

<a name="window"></a>

## Window
- ```app.NewWindow``` returns a 
  [app.Window](https://godoc.org/github.com/murlokswarm/app#Window) 
  and an **error**.

- ```app.Window``` becomes ```app.WindowConfig```

    app.Window fields (v1) | app.WindowConfig fields (v2)
    --| --
    ```Vibrancy``` | ```Mac.BackgroundVibrancy```
    ```Borderless``` | removed

<a name="ctx-menu"></a>

## Context menu
- ```app.NewContextMenu``` returns a 
  [app.Menu](https://godoc.org/github.com/murlokswarm/app#Menu) 
  and an **error**.

<a name="dock"></a>

## Dock
- Method signatures return errors:

    Docker (v1) | DockTile (v2)
    -- | --
    ```SetIcon(imageName string)``` | ```SetIcon(name string) error```
    ```SetBadge(v interface{})``` | ```SetBadge(v interface{}) error```

<a name="picker"></a>

## File picker
- ```app.NewFilePicker``` becomes ```app.NewFilePanel```

- ```app.FilePicker``` becomes ```app.FilePanelConfig```

    app.FilePicker fields (v1) | app.FilePanelConfig fields (v2)
    -- | --
    ```NoDir``` | ```IgnoreDirectories```
    ```NoFile``` | ```IgnoreFiles```
    ```OnPick``` | ```OnSelect```

