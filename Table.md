# Delta Table
The table in [Delta Lake](https://github.com/davidkhala/delta/wiki/lake)
- >[Delta tables are schema abstractions over data files that are stored in Delta format](https://learn.microsoft.com/en-us/training/modules/work-delta-lake-tables-fabric/2-understand-delta-lake)
- [Doc: Create a Delta table](https://docs.delta.io/latest/quick-start.html#create-a-table)
- 采用[snappy](https://github.com/google/snappy)压缩

Portability
- Remember to copy files without changing the timestamps to ensure that the time travel with timestamps will be consistent.