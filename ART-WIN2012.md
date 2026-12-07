# Prometheus for legacy Windows (Server 2012 R2)

This fork builds Prometheus 3.16.0 for Windows Server 2012 R2 and other legacy
Windows hosts. Upstream Prometheus 3.16 uses Go 1.26, and Go 1.21+ no longer
supports Windows 7 / Server 2008 R2 / Server 2012 / Server 2012 R2.

Build steps in this fork (see `.github/workflows/win2012-build.yml`):

1. Build the web UI with Node/pnpm: `make assets assets-compress`. This creates
   `web/ui/static` and generates `web/ui/embed.go`.
2. Build with [go-legacy-win7](https://github.com/thongtech/go-legacy-win7)
   1.27.4-1:
   ```bash
   export GOROOT=/path/to/go-legacy-win7
   export PATH="$GOROOT/bin:$PATH"
   export GOTOOLCHAIN=local
   CGO_ENABLED=0 GOOS=windows GOARCH=amd64 go build \
     -tags "netgo builtinassets" -trimpath -o prometheus.exe ./cmd/prometheus
   ```

The workflow package contains only `prometheus.exe`, `LICENSE` and `NOTICE`;
the web UI is embedded in the executable. Start it with the usual flags, for
example:

```cmd
prometheus.exe --config.file=prometheus.yml --storage.tsdb.path=data --web.listen-address=127.0.0.1:9090
```
