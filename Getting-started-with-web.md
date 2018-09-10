## Getting started

```sh
# Get the latest version:
goapp update -v

# Go to your repo:
cd YOUR_REPO

# Init repo (if new):
goapp web init -v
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

    app.Run(&web.Driver{
        URL: "/hello",
    })
}
```

## Build and run

```sh
# Build a .wapp:
goapp web build

# Build and run a .wapp:
goapp web run

# Build, run and launch main page on default browser:
goapp web run -b

# Help:
goapp web -h
```