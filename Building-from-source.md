```sh
# Clone telegraf to your GOPATH (incl. all plugins/dependencies)
go get -u github.com/influxdb/telegraf/...
cd $GOPATH/src/github.com/influxdb/telegraph

# Build binaries to the pkg/ directory
./release.sh
```

This will currently build binaries for the following OS/architectures:

- **linux/amd64**
- **linux/386**
- **linux/arm**
- **darwin/amd64**