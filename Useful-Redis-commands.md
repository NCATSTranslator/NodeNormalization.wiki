It is possible to observer the progress of the load opening a command line _within the container_ and issuing Redis commands.

_View the number of keys loaded so far._
 ```shell
redis-cli info keyspace
```

_Once the database has completed loading it is recommended that the Redis database be persisted to disk._
```shell
redis-cli save
```

_Monitor the database to determine if the save has completed._
```shell
redis-cli info persistence
```