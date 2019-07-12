## When to Log

Log a message if an error occurs but the plugin can continue working.  For
example if the plugin handles several servers and only one of them has a fatal
error, it can be logged as an error.

Use logging judiciously for debug purposes.  Since Telegraf does not currently
support setting the log level on a per module basis, it is especially important
to not over do it with debug logging.

If the plugin is listening on a socket, log a message with the address of the socket:
```
log.Printf("I! [inputs.socket_listener] Listening on %s://%s", protocol, l.Addr())
```

## When not to Log

Don't use logging to emit performance data or other meta data about the plugin,
instead use the `internal` plugin and the `selfstats` package.

Don't log fatal errors in the plugin that require the plugin to return, instead
return them from the function and Telegraf will handle the logging.

Don't log for static configuration errors, check for them in a plugin `Init()`
function and return an error there.

In input and aggregator plugins prefer to use the `acc.AddError()` function to
report errors over logging directly.

## Log Level

Ensure that you don't log a warning every time a plugin is called for
situations that are normal on some systems.

## Style

A full log message example is:
```go
log.Printf("D! [inputs.tail] Recording offset %d for file: %s", offset, tailer.Filename)
```

Log messages should begin with a character to indicate the log level:
- `D!` Debug
- `I!` Info
- `W!` Warning
- `E!` Error

Next comes the module name, for a plugin this is the type of the plugin and the
name of the plugin:
```
[inputs.tail]
```

Finally the log message should be capitalized and be a single line.

If it includes data received from another system or process, such as the text
of an error message, the text should be quoted with `%q`.  Use the `%v` format
for the Go error type instead of `%s` to ensure a nil error is printed.
