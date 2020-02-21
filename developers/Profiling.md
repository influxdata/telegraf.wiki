Use the `--pprof-addr` option to enable the profiler, the easiest way to do
this is to add this line to `/etc/default/telegraf`:
```
TELEGRAF_OPTS="--pprof-addr localhost:6060"
```

Restart Telegraf to activate the profile address.

#### Trace Profile
Collect a trace during the time where the performance issue is occurring.  This
example collects a 10 second trace and runs for 10 seconds:
```
curl 'http://localhost:6060/debug/pprof/trace?seconds=10' > trace.bin
```

The `trace.bin` file can be sent in for analysis or, if desired, you can
analyze the trace with:
```
go tool trace trace.bin
```

#### Memory Profile
Collect a heap memory profile:
```
curl 'http://localhost:6060/debug/pprof/heap' > mem.prof
```

Analyze:
```
$ go tool pprof trace.bin
(pprof) top5
```


#### CPU Profile
Collect a 30s CPU profile:
```
curl 'http://localhost:6060/debug/pprof/profile' > cpu.prof
```

Analyze:
```
go tool pprof cpu.prof
(pprof) top5
```
