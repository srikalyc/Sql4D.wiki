## The Indexer Agent
 Indexer Agent can be seen as a (oozie like)scheduler that instantiates a bunch of indexer tasks and manages its lifecycle (start, done, rerun etc). The tasks could be "ingesting data for a DataSource(aka table)" for a particular timestamp. The SQL inserts can ingest from local filesystem/HDFS and should be template based paths(more about this later).  

```sql
 INSERT_HADOOP INTO abf (timestamp , provider , title, uuid, DOUBLE_SUM(click) AS click) 
   FROM 'hdfs://127.0.0.1:9000/srikalyan/druid_data/{YEAR}{MONTH}{DAY}{HOUR}{MIN}/*gz' 
   WHERE interval BETWEEN '2014-10-31T00:00:00Z' AND '2014-11-04T00:00:00Z' DELIMITER('\u0001','\n')
```

## Bootstrapping
