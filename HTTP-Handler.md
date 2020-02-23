## Table of Contents

- [Description](#description)
- [Usage](#usage)
- [Static resources](#static-resources)
  - [CSS](#css)
  - [JavaScript](#javascript)

## Description

The HTTP handler is what is serving a progressive web app and its resources:

- **app.wasm:** The web assembly binary built with `GOARCH=wasm GOOS=js go build -o app.wasm`
- **app.js:** The JavaScript file that load the web assembly binary and initialize service workers
- **app-worker.js:** a JavaScript support file required by Go wasm programs to run
- **manifest.json:** A simple JSON file that tells the browser about a web app and how it should behave when 'installed' on the user's mobile device or desktop
- **app.css:** A CSS file that contains the package default styles
- **CSS files:** The styles used by the app
- **JavaScript files:** Thes scripts used by the app
- **Other static resources:** Images, fonts, sounds, ...

It is used in servers or cloud functions.

## Usage

The HTTP handler is implemented in the [app.Handler](https://pkg.go.dev/github.com/maxence-charriere/app/pkg/app#Handler) struct. All its fields are about set up app data such as:

- Title
- Metadata
- Icons
- CSS files
- JavaScript files
- PWA manifest data

```go
h := &app.Handler{
    Name:        "Luck",
    Author:      "Maxence Charriere",
    Description: "Lottery numbers generator.",
    Icon: app.Icon{
        Default: "/web/icon.png",
    },
    Keywords: []string{
        "EuroMillions",
        "MEGA Millions",
        "Powerball",
    },
    ThemeColor:      "#000000",
    BackgroundColor: "#000000",
    Styles: []string{
        "/web/luck.css",
    },
    Version: "wIKiverSiON",
}
```

Then it can be used with the [standard http package](https://golang.org/pkg/net/http/) to build a server.

```go
err := http.ListenAndServe(":7000", h)
if err != nil {
    // handle error
}
```

## Static resources

Statics resources are resources such as CSS files, JavaScript files, images, sounds and so on.

They must be located in a directory named `web` at the same location as the server binary. For security reasons, the app.Handler only serves files from within the web directory.

```sh
cmd/luck-server     # Server directory
├── app.wasm        # App binary (built with `GOARCH=wasm GOOS=js go build -o app.wasm`)
├── luck-server     # Server binary (build with `go build`)
├── main.go         # Server code
└── web             # Web directory where static resources must be located
    ├── icon.png    # Image
    └── luck.css    # CSS file
```

### CSS

[CSS](https://en.wikipedia.org/wiki/Cascading_Style_Sheets) files are file containing styles to shape the look of the progressive web app.

In addition to being located in the web directory, they must be referenced in the [app.Handler](https://pkg.go.dev/github.com/maxence-charriere/app/pkg/app#Handler) in order to have their styles available within the app.

Example of a CSS file named `web/luck.css`:

```go
h := &app.Handler{
    Styles: []string{
        "/web/luck.css",
    },
}
```

### JavaScript

Even if this package is about using Go rather than JavaScript, there are still some use cases where JS might still be required.

Like CSS files, JavaScript files must also be located in the web directory and referenced in the [app.Handler](https://pkg.go.dev/github.com/maxence-charriere/app/pkg/app#Handler).

Example of a JavaScript file named `web/luck.js`

```go
h := &app.Handler{
    Scripts: []string{
        "/web/luck.js",
    },
}
```
