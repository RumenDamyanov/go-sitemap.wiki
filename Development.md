# 🧪 Development

```bash
make quality
go test ./...
go test -coverprofile=coverage.out ./...
```

`make quality` runs `go vet` and `go test`. `make check` also formats the tree and runs golangci-lint when it is installed.

See [CONTRIBUTING.md](https://github.com/RumenDamyanov/go-sitemap/blob/master/CONTRIBUTING.md).
