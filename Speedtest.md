## Speedtest

The [speedtest][] utility can measure network speed statistics and output in an easy to parse CSV format.
```toml
[[inputs.exec]]
  name_override = "speedtest"
  interval = "1h"
  timeout = "30s"
  commands=["speedtest --csv"]
  csv_column_names = ["server_id", "sponsor", "server_name", "timestamp", "distance", "ping", "download", "upload", "share", "ip_address"]
  csv_column_types = ["string", "string", "string", "string", "float", "float", "float", "float", "string", "string"]
  csv_timestamp_column = "timestamp"
  csv_timestamp_format = "2006-01-02T15:04:05.000000Z"
  csv_tag_columns = ["ip_address", "server_name"]
  data_format = "csv"
```

```
speedtest,host=example.org,ip_address=93.184.216.34,server_name=San\ Francisco\,\ CA distance=4.047618222962368,download=21791823.276780672,ping=27.831,server_id="603",share="",sponsor="Unwired",upload=1687538.1684044672 1592008149000000000
```

[speedtest]: https://github.com/sivel/speedtest-cli