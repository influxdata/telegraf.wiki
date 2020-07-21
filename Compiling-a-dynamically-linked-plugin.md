# Compiling a dynamically-linked plugin

How to take a Go-language Telegraf plugin and compile it to a binary that can be called from Telegraf.

### Criticisms

This method of compiling external plugins still requires a custom build of Telegraf, since Telegraf is not currently built with plugin support enabled by default (it adds a lot to the binary size). See Alternatives in the next section for options that don't require custom builds of Telegraf.

### Alternatives

Before heading down this road, know that there are other options today. The execd suite ([inputs](https://github.com/influxdata/telegraf/tree/master/plugins/inputs/execd), [processors](https://github.com/influxdata/telegraf/tree/master/plugins/processors/execd), [outputs](https://github.com/influxdata/telegraf/tree/master/plugins/outputs/execd)) of plugins allow you to write plugins in any language, and the [Go Shim](https://github.com/influxdata/telegraf/tree/master/plugins/common/shim) allows you to run Go-language plugins matching our plugin interface external to the Telegraf binary.

## The Process

1. build a plugin [using this](https://github.com/danielnelson/telegraf-plugins) as an example
1. build the plugin with a command like `go build -o my_plugin.so -buildmode=plugin .` (this outputs your plugin as a .so file)
1. checkout and build Telegraf from source so you have the exact same build and reduce the chance of conflicts `go build -o Telegraf -tags goplugin cmd/telegraf/telegraf.go`. This is necessary because Telegraf is not built with `-tags goplugin` by default.
1. add your plugin to your telegraf.conf as per usual
1. run Telegraf with your config and point to the directory where you keep your .so plugin files. eg `telegraf --config telegraf.conf --plugin-directory /telegraf-plugins/`
1. You may need to set `CGO_ENABLED=1` env variable before building depending on target architecture and plugin dependencies, but you can try without it, first.

If you run into problems there are some existing tickets covering common issues: [#7162](https://github.com/influxdata/telegraf/issues/7162) [#7027](https://github.com/influxdata/telegraf/issues/7027)
