## MTR

The [MTR][] tool can be used to perform a traceroute and emit the data in easily parsable CSV format ([ref][]).

[MTR]: http://www.bitwizard.nl/mtr/
[ref]: https://github.com/influxdata/telegraf/issues/2509#issuecomment-486693499

```toml
[[inputs.exec]]
  commands=["mtr -C -n host1", "mtr -C -n host2" ]
  timeout = "40s"
  data_format = "csv"
  csv_skip_rows = 1
  csv_column_names=[ "", "", "status","dest","hop","ip","loss","snt","", "","avg","best","worst","stdev"]
  name_override = "mtr"
  csv_tag_columns = ["dest", "hop", "ip"]
```

```
mtr,dest=example.org,host=probe avg=0.8,best=0.29,hop=1i,ip="X.X.X.X",loss=0,snt=10i,status="OK",stdev=1.1,worst=4.6 1556201959000000000
mtr,dest=example.org,host=probe avg=0.89,best=0.66,hop=2i,ip="X.X.X.X",loss=0,snt=10i,status="OK",stdev=0,worst=1.12 1556201959000000000
mtr,dest=example.org,host=probe avg=0,best=0,hop=3i,ip="???",loss=100,snt=10i,status="OK",stdev=0,worst=0 1556201959000000000
mtr,dest=example.org,host=probe avg=1.03,best=0.73,hop=4i,ip="X.X.X.X",loss=0,snt=10i,status="OK",stdev=0,worst=1.53 1556201959000000000
mtr,dest=example.org,host=probe avg=1.1,best=0.72,hop=5i,ip="X.X.X.X",loss=0,snt=10i,status="OK",stdev=0,worst=1.6 1556201959000000000
mtr,dest=example.org,host=probe avg=0.96,best=0.73,hop=6i,ip="X.X.X.X",loss=0,snt=10i,status="OK",stdev=0,worst=1.54 1556201959000000000
mtr,dest=example.org,host=probe avg=1.78,best=1.78,hop=7i,ip="212.3.235.197",loss=90,snt=10i,status="OK",stdev=0,worst=1.78 1556201959000000000
mtr,dest=example.org,host=probe avg=0,best=0,hop=8i,ip="???",loss=100,snt=10i,status="OK",stdev=0,worst=0 1556201959000000000
mtr,dest=example.org,host=probe avg=93.31,best=90.16,hop=9i,ip="4.68.73.106",loss=0,snt=10i,status="OK",stdev=5.03,worst=106.32 1556201959000000000
mtr,dest=example.org,host=probe avg=85.17,best=84.51,hop=10i,ip="152.195.65.129",loss=0,snt=10i,status="OK",stdev=0.82,worst=87.67 1556201959000000000
mtr,dest=example.org,host=probe avg=83.71,best=83.64,hop=11i,ip="93.184.216.34",loss=0,snt=10i,status="OK",stdev=0,worst=83.82 1556201959000000000
```
