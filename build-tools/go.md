# Go

[Back to Build tools](README.md)

One tool does everything: `go`. The result is a single binary with no runtime to install.

| File | Is |
|---|---|
| `go.mod` | Direct and indirect modules, and the Go version |
| `go.sum` | A checksum for each module. **Commit both files** |

## The CI build

```bash
go mod download                 # get the modules
go mod verify                   # check them against go.sum
go vet ./...                    # find likely mistakes
go test -race -coverprofile=coverage.out ./...
CGO_ENABLED=0 go build -trimpath -ldflags "-s -w -X main.version=$(git describe --tags --always)" -o bin/ ./cmd/...
```

| Flag | Does |
|---|---|
| `CGO_ENABLED=0` | Static binary, runs in `scratch` or distroless |
| `-trimpath` | Leaves your folder names out of the binary. Needed for repeatable builds |
| `-ldflags "-s -w"` | Drops debug tables. Smaller file |
| `-X main.version=...` | Sets a variable at build time. **Never use it for a secret** |
| `-race` | Finds data races. Tests only, it is slow and needs cgo |

## Daily commands

| Command | Use |
|---|---|
| `go run ./cmd/api` | Compile and run |
| `go test ./...` | Run all tests |
| `go test -run TestLogin -v ./internal/auth` | Run one test |
| `go test -count=1 ./...` | Ignore cached results |
| `go test -fuzz=FuzzParse -fuzztime=30s ./internal/parser` | Fuzz one function |
| `go test -bench=. -benchmem ./...` | Benchmarks |
| `go tool cover -func=coverage.out` | Coverage for each function |
| `gofmt -l .` | List files that are not formatted |
| `golangci-lint run` | Many linters at once |
| `GOOS=linux GOARCH=arm64 go build ./cmd/api` | Build for another platform |
| `go version -m bin/api` | Go version and modules inside a binary |
| `go clean -cache` | Clear the build cache |

## Modules

| Command | Use |
|---|---|
| `go mod init github.com/ACME/shop` | Start a module |
| `go get example.com/lib@v1.4.2` | Add or change to a version |
| `go get -u=patch ./...` | Take patch updates only |
| `go mod tidy` | Add what is missing, remove what is unused |
| `go mod tidy -diff` | Fail if `go.mod` or `go.sum` is out of date. **Good in CI** |
| `go list -m -u all` | List newer versions |
| `go mod why -m example.com/lib` | Show why a module is needed |
| `go mod graph` | Show the whole graph |
| `go mod vendor` | Copy modules into `vendor/` |

Go picks the **lowest** version that meets every requirement. It does not jump to the newest one, so a build gives the same result next year.

A major version from 2 up is part of the path: `example.com/lib/v2`.

## Private modules and Nexus

```bash
go env -w GOPRIVATE='github.com/ACME/*'                                   # no public proxy, no public checksum lookup
go env -w GOPROXY='https://nexus.example.com/repository/go-group/'        # no ",direct": nothing bypasses Nexus
git config --global url."git@github.com:ACME/".insteadOf "https://github.com/ACME/"
```

| Setting | Does |
|---|---|
| `GOPROXY` | Where modules come from |
| `GOSUMDB` | Public log of checksums. Leave it on |
| `GOPRIVATE` | Modules that must not be looked up in public. Without it, private names leak to the public proxy |
| `GOTOOLCHAIN=local` | Do not download another Go version by itself |

## Security checks

```bash
go install golang.org/x/vuln/cmd/govulncheck@latest
govulncheck ./...                     # source: reports only vulnerable code that you really call
govulncheck -mode=binary bin/api      # a finished binary
gosec ./...                           # insecure patterns
```

`govulncheck` gives few false alarms, because it follows the calls. Many findings are in the standard library. The fix for those is a **newer Go version** and a rebuild, not a module update.

Scanners such as Trivy read the module list from the binary, so do not remove it.

## In a container

```dockerfile
# syntax=docker/dockerfile:1
FROM golang:1.27 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod go mod download
COPY . .
RUN --mount=type=cache,target=/go/pkg/mod --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /out/api ./cmd/api

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/api /api
EXPOSE 8080
ENTRYPOINT ["/api"]
```

The final image has no shell and no package manager. It contains CA certificates and time zones, which `scratch` does not.

## Problem to fix

| Message | Fix |
|---|---|
| `missing go.sum entry` | `go mod tidy`, commit `go.sum` |
| `updates to go.mod needed` | `go mod tidy` |
| `checksum mismatch` | **Stop.** The module changed after you locked it. Find out why before you touch `go.sum` |
| `410 Gone` or `terminal prompts disabled` | Private module: set `GOPRIVATE` and Git credentials |
| `go.mod requires go >= 1.27` | Update Go in CI and in the Dockerfile |
| `no such file or directory` when the container starts | Built with cgo, but the image has no libc. Set `CGO_ENABLED=0` |
| `x509: certificate signed by unknown authority` in `scratch` | Use distroless, or copy the CA file |
| Slow CI | Cache `~/go/pkg/mod` and `~/.cache/go-build` |
