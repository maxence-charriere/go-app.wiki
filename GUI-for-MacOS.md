## Getting started

```sh
# Get the latest version:
goapp update -v

# Go to your repo:
cd YOUR_REPO

# Init repo (if new):
goapp mac init -v
YOUR_EDITOR main.go
```

## Code

```go
// YOUR_REPO/main.go

// Compo:
type Hello struct {
    Name string
}

func (h *Hello) Render() string {
    return `
<div class="Hello">
    <h1>
        Hello
        {{if .Name}}
            {{.Name}}
        {{else}}
            world
        {{end}}!
    </h1>
    <input value="{{.Name}}" placeholder="Write a name..." onchange="Name" autofocus>
</div>
    `
}

func main() {
    app.Import(&Hello{})

    app.Run(&mac.Driver{
        URL: "/hello",
    })
}
```

## Build and run

```go
# Build a .app:
goapp mac build

# Build and run a .app:
goapp mac run

# Help:
goapp mac build -h
```

If you want to customize the package, refer to:
- https://github.com/murlokswarm/app/blob/master/drivers/mac/driver.go#L46
- https://github.com/murlokswarm/app/blob/master/drivers/mac/bundle.go