# Ebitengine Demo

A small program written in [Go](https://go.dev) with [Ebitengine](https://ebitengine.org):
the letters of "TELETYPE GAMES" ride a sine wave with drop shadows, cycling through a
five-colour palette. It is the demo of the WarpEngine `ebitengine` platform, and it is
in the catalog as `ebitenginedemo`.

## Build

```sh
make run        # builds into bin/ and runs it
make check      # go vet ./...
make web        # the WebAssembly build into dist/
```

The CI (`.woodpecker.yaml`, `platform: ebitengine`) builds the web build and the
desktop binaries; a version tag releases them.

## License

MIT, see `LICENSE`.
