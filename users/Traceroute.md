## MTR

The [MTR][] tool can be used to perform a traceroute and emit the data in easily parsable CSV format ([ref][]).

[MTR]: http://www.bitwizard.nl/mtr/
[ref]: https://github.com/influxdata/telegraf/issues/2509#issuecomment-486693499

```toml
[[inputs.exec]]
  commands=["mtr -C -n example.org"]
  timeout = "40s"
  data_format = "csv"
  csv_skip_rows = 1
  csv_column_names=[ "", "", "status","dest","hop","ip","loss","snt","", "","avg","best","worst","stdev"]
  name_override = "mtr"
  csv_tag_columns = ["dest", "hop", "ip"]
```

```
mtr,dest=example.org,hop=1,host=loaner,ip=10.13.49.1 avg=0.66,best=0.36,loss=0,snt=10i,status="OK",stdev=0,worst=1.08 1569527324000000000
mtr,dest=example.org,hop=2,host=loaner,ip=76.218.212.1 avg=23.41,best=19.38,loss=0,snt=10i,status="OK",stdev=3.73,worst=29.6 1569527324000000000
mtr,dest=example.org,hop=3,host=loaner,ip=71.148.135.76 avg=19.21,best=18.74,loss=0,snt=10i,status="OK",stdev=0,worst=19.89 1569527324000000000
mtr,dest=example.org,hop=4,host=loaner,ip=12.122.149.186 avg=25.51,best=18.77,loss=0,snt=10i,status="OK",stdev=5.77,worst=34.13 1569527324000000000
mtr,dest=example.org,hop=5,host=loaner,ip=12.122.114.5 avg=20.96,best=19.24,loss=0,snt=10i,status="OK",stdev=1.29,worst=23.45 1569527324000000000
mtr,dest=example.org,hop=6,host=loaner,ip=192.205.32.238 avg=24.21,best=22.03,loss=0,snt=10i,status="OK",stdev=3.02,worst=31.12 1569527324000000000
mtr,dest=example.org,hop=7,host=loaner,ip=152.195.85.133 avg=23.11,best=20.26,loss=0,snt=10i,status="OK",stdev=4.83,worst=33.45 1569527324000000000
mtr,dest=example.org,hop=8,host=loaner,ip=93.184.216.34 avg=21.09,best=20.43,loss=0,snt=10i,status="OK",stdev=0.67,worst=23.14 1569527324000000000
```