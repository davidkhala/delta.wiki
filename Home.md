Welcome to the delta wiki!

[What is Delta](https://docs.databricks.com/en/introduction/delta-comparison.html)

# [Delta Lake](https://delta.io/)
Github [org](https://github.com/delta-io), [major repos](https://github.com/delta-io/delta)

open-source data management for the lakehouse

- Adding an ACID transactional storage layer on top of object storage
- data versioning and time travel(e.g. rollback)
- handle both batch and streaming data in a unified way


Donoted to Linux Foundation
- [LF announcement](https://www.linuxfoundation.org/press/press-release/the-delta-lake-project-turns-to-linux-foundation-to-become-the-open-standard-for-data-lakes)
- [Databricks annoucement](https://www.databricks.com/blog/2019/10/16/delta-lake-now-hosted-by-the-linux-foundation-to-become-the-open-standard-for-data-lakes.html)
- it was launch in October 2017
- from Databricks, by Oct 2019

## DeltaLogs
[Delta Lake transaction Log](https://github.com/delta-io/delta/blob/master/PROTOCOL.md)
- **Table Ledger**: single source of truth trackcing table changes
- guarantees atomicity of [Delta Lake](#delta-lake)
- transaction details are logged in JSON format.

## Delta Table
The table in [Delta Lake](#delta-lake)
- >[Delta tables are schema abstractions over data files that are stored in Delta format](https://learn.microsoft.com/en-us/training/modules/work-delta-lake-tables-fabric/2-understand-delta-lake)
- [Doc: Create a Delta table](https://docs.delta.io/latest/quick-start.html#create-a-table)


## Delta engine
A query optimizer for [Delta Lake](#delta-lake)
- Proprietary to Databricks
- for performance of Spark SQL, Databricks SQL and Dataframe operations
- apply [push down](https://github.com/davidkhala/data-integration/wiki/push-down) design

# Delta Live Tables (DLT): Data pipeline framework
DLT is not a table
- It manage the data flow, task orchestration, **data quality and error handling**
- It offers declarative pipeline development
- It contains pipeline, the main unit of execution
- It manages many [Delta tables](#delta-table)
- proprietary to Databricks


# Delta Sharing
An open protocol for secure data sharing

