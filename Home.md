Package to build multi platform apps with Go, HTML and CSS.

## Table of Contents

- [Package structure](#package)
	- [CSS](#css)
	- [Javascript](#js)
- [Packagers](#pack)

<a name="package"></a>

## Package structure
```
package/            # Your package.
    resources/      # Root for resources. Should contain only files related to app functionment.
        css/        # All the .css files.
        js/         # All the .js files (optional).
    main.go         # Your main.
    *.go            # Other .go files.
```

<a name="css"></a>

### CSS
**.css** files should be located in ```resources/css```.
They will be automatically included to webview based elements.
eg [windows](https://godoc.org/github.com/murlokswarm/app#Window).

<a name="js"></a>

### Javascript
**.js** files should be located in ```resources/js```.
They will be automatically included to webview based elements.
eg [windows](https://godoc.org/github.com/murlokswarm/app#Window).

Javascript should not be used. Nevertheless, it is allowed in case there is a
problem that this framework could not solve yet.

<a name="resmark"></a>

### Resources in Markup
Filenames are **relative** to the **resources** directory.