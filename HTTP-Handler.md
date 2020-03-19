## Table of Contents

- [Description](#description)
- [Usage](#usage)
- [Root directory](#root-directory)
- [Static resources](#static-resources)
  - [CSS](#css)
  - [JavaScript](#javascript)
- [Version](#version)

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

The handler also provides offline mode. It can be used to build servers and cloud functions.

## Usage

The HTTP handler is implemented in the [Handler](https://pkg.go.dev/github.com/maxence-charriere/go-app/v6/pkg/app#Handler) struct. All its fields are about setting up app data such as:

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

## Root directory

The root directory is the directory used by the handler to serve files such as WebAssembly binary and static resources.

```sh
ROOT_DIR
├── app.wasm
└── web
    └── Static resources...
```

By default set as the directory where the server binary is located, it can be changed to:

- Another local location.
- A cloud storage bucket such as [Amazon S3](https://aws.amazon.com/s3/) or [Google Cloud Storage](https://cloud.google.com/storage), which is very useful in a scenario where a PWA is deployed on a cloud function to reduce function counter.

```go
h := app.Handler{
    RootDir: "CUSTOM_LOCATION",
}
```

## Static resources

Statics resources are resources such as CSS files, JavaScript files, images, sounds and so on.

They must be located in a directory named `web` in the [root directory](#root-directory). For security reasons, the [Handler](https://pkg.go.dev/github.com/maxence-charriere/go-app/v6/pkg/app#Handler) only serves static files from within the web directory.

```sh
cmd/luck-server     # Root directory
├── app.wasm        # App binary:      Accessible from /app.wasm
├── luck-server     # Server binary:   Not accessible
├── main.go         # Server source:   Not accessible
└── web             # Web directory:   Where static resources must be located
    ├── icon.png    # Image:           Accessible from /web/icon.png
    └── luck.css    # CSS file:        Accessible from /web/luck.css
```

### CSS

[CSS](https://en.wikipedia.org/wiki/Cascading_Style_Sheets) files are file containing styles to shape the look of the progressive web app.

In addition to being located in the web directory, they must be referenced in the [Handler](https://pkg.go.dev/github.com/maxence-charriere/go-app/v6/pkg/app#Handler) in order to have their styles available within the app.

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

Like CSS files, JavaScript files must also be located in the web directory and referenced in the [Handler](https://pkg.go.dev/github.com/maxence-charriere/go-app/v6/pkg/app#Handler).

Example of a JavaScript file named `web/luck.js`:

```go
h := &app.Handler{
    Scripts: []string{
        "/web/luck.js",
    },
}
```

## Version

As mentioned previously, the handler supports offline mode for progressive web apps.

To do this, the browser is caching most of the app resources. The way it knows if there is changes in the app is by looking for changes on `app-worker.js`.

When generating the app worker, the handler is inserting the version in the worker code, which makes it different at each version change, and allows to trigger PWA updates on the browser.

Defining a version is done depending on the situation:

- **Development:** The version should be set to an empty string. Doing so will change the version at each server start.

  ```go
    h := &app.Handler{
        Version: "",
    }
  ```

  Note that if you update the wasm application, you must also relaunch the server in order to see the changes in the browser.

- **Online deployment:** The version should be set in order to avoid that the browser continuously makes updates when there are multiple instances serving the app.

  ```go
    h := &app.Handler{
        Version: "wIKiverSiON",
    }
  ```
