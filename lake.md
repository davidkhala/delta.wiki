# [Delta Lake](https://delta.io/)
Github [org](https://github.com/delta-io), [major repos](https://github.com/delta-io/delta)

open-source data management for the lakehouse

- Adding an ACID transactional storage layer on top of object storage
- data versioning and time travel(e.g. rollback)
- handle both batch and streaming data in a unified way

## History

Donoted to Linux Foundation
- it originates in October 2017
- Donated from Databricks, by Oct 2019
  - [LF announcement](https://www.linuxfoundation.org/press/press-release/the-delta-lake-project-turns-to-linux-foundation-to-become-the-open-standard-for-data-lakes)
  - [Databricks annoucement](https://www.databricks.com/blog/2019/10/16/delta-lake-now-hosted-by-the-linux-foundation-to-become-the-open-standard-for-data-lakes.html)

## Runtime
option 1: runs on top of existing data lake

option 2: runs on top of Apache Spark


## ACID
concurrently multi-writes: Delta Lake supports multiple writes simultaneously
- Delta Lake does **locking** to make sure that queries writing to a table from multiple requester at the same time won’t corrupt the table.

