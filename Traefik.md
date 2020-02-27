# Traefik

InfluxDB, Telegraf, and Traefik work well together, since Traefik speaks the Influx line protocol natively.

For example, you can start Traefik with the following settings to enable writing out metrics to InfluxDB:

```sh
INFLUX_URL=influxdb.or.telegraf.address:8186
traefik --metrics.influxdb=true --metrics.influxdb.address=$INFLUX_URL --metrics.influxdb.protocol=http
```

This can write directly to InfluxDB, or it can write into Telegraf by enabling the influxdb_listener plugin:

```toml
[[inputs.influxdb_listener]]
  ## Address and port to host HTTP listener on
  service_address = ":8186"

  read_timeout = "10s"
  write_timeout = "10s"
  max_body_size = "500MiB"
  max_line_size = "64KiB"
```

You can find more information for this on [Traefik's InfluxDB metrics](https://docs.traefik.io/observability/metrics/influxdb/) page