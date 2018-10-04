Use the `--pprof-addr` option to enable the profiler, the easiest way to do
this is to add this line to `/etc/default/telegraf`:
```
TELEGRAF_OPTS="--pprof-addr localhost:6060"
```

Restart Telegraf and collect a trace during the time where the performance
issue is occurring.  This example collects a 10 second trace and runs for 10
seconds:
```
curl 'http://localhost:6060/debug/pprof/trace?seconds=10' > trace.bin
```
