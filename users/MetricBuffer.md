The metric buffer is a data structure in the Telegraf agent that holds metrics
until the output can successfully write them.

You can control the default size of the metric buffer by modifing the
`metric_buffer_limit` setting in the [agent][] section of the configuration
file.  Output plugins can override this default in their plugin definition to
allow for per output buffer sizes.

## Sizing

The size of the `metric_buffer_limit` is the primary factor in determining the
maximum amount of memory Telegraf will use.  This value should be high enough
to avoid metrics being dropped when an output is down, but not so high that you
do run out of memory or otherwise impact the system.

The best way to determine the correct setting is to inspect the rate of metrics
that Telegraf is producing.  This can be done by enabling the `internal` input
plugin which will send status metrics about Telegraf's status to the output
plugins.  To determine the total number of metrics produced sum the
`metrics_gathered` field in the `internal_gather` plugin:
```
select non_negative_derivative(sum(metrics_gathered), 1m) from internal_gather where host = 'example.org' and time > now() - 1h group by time(1m);
```

Adjust the time bounds and grouping to get a good sense for the typical amount
of metrics you are producing.  For example, you may have a daily or weekly
cycle for your load.

Now that you have the rate that metrics are being produced, multiply this by
the amount of downtime coverage you need:
```
600 metrics/minute * 30 minutes = 20,000 metrics
```

Finally, consider how much memory you have available if you need to lower your
desired amount of downtime coverage.

The amount of memory depends heavily on the contents of the metrics.  However,
here are some memory estimates using Telegraf 1.12.0 with a single output:

metric_buffer_limit | RSS memory
------------------- | ----------:
10,000              |     84M
100,000             |    287M
1,000,000           |  2.348G
10,000,000          | 14.060G

The best way to measure the actual memory use for your workload is by having
Telegraf write to a file output as well as the usual output.  Once you have
collected enough data you can load this into another Telegraf instance using
the tail input and an exec output that always fails, filling the metric buffer
limit until it overflows.  Check the memory usage using `top` or `ps`.

[agent]: https://github.com/influxdata/telegraf/blob/master/docs/CONFIGURATION.md#agent
