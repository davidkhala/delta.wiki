
<img alt="image" src="https://github.com/user-attachments/assets/5078be0b-32be-4dbf-868d-b7412c9afe39" />

# Delta Universal Format
allows Delta Lake tables to be read as if they were Apache Iceberg or Apache Hudi tables
- aka. Delta UniForm
- Reason: All three formats (Delta Lake, Iceberg, Hudi) use Apache Parquet for data storage. 
  - The key difference lies in their metadata layers.
- UniForm can automatically and asynchronously generates the necessary metadata for Iceberg and Hudi
