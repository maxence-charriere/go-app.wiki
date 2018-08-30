Get the latest version:
```sh
go get -u -v github.com/murlokswarm/app/...
```

It should install https://github.com/murlokswarm/app/tree/master/cmd/goapp.

Then go to your `main.go` location and type the command below:
```sh
# Build a .app:
goapp mac build

# Run a .app:
goapp mac run YOUR_APP.app

# Build and run a .app:
goapp mac run

# Help:
goapp Mac build -h
```

If you want to customize the package, refer to:
- https://github.com/murlokswarm/app/blob/master/drivers/mac/driver.go#L46
- https://github.com/murlokswarm/app/blob/master/drivers/mac/bundle.go