# [Delta Lake API](https://docs.delta.io/latest/delta-apidoc.html)
[Is it independent from Spark?](https://stackoverflow.com/questions/67181870/delta-lake-independent-of-apache-spark)


## Delta Spark
API Docs
- [python](https://docs.delta.io/latest/api/python/spark/index.html)
- [Scala](https://docs.delta.io/latest/api/scala/spark/io/delta/tables/index.html)
- [java](https://docs.delta.io/latest/api/java/spark/index.html)

## Delta Rust
[Crate `deltalake`](https://docs.rs/deltalake/latest/deltalake/)

# [Delta Transaction Protocol](https://github.com/delta-io/delta/blob/master/PROTOCOL.md)
Databricks Runtime, Spark Delta Connector and 3rd party implementation must be strictly compliant to Delta Transaction Protocol

Downgrade by `DROP FEATURE`
- 2pc operation
  - p1: 运行 DROP FEATURE，禁用相关属性，重写数据文件，等待 24 小时。
  - p2: 再次运行 DROP FEATURE ... TRUNCATE HISTORY，清除历史记录并降级协议。
 

