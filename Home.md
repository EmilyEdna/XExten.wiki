## # Get started quickly！

### 1. How to get?
***
Download the latest version on Nuget。 
### 2. How to use cache engineering
When using Redis as a cache, please configure the Redis link. If you use MongoDB, you need to configure the database name, like this`"RedisConnectionString": "127.0.0.1:6379","MongoDBConnectionString": "mongodb://127.0.0.1:27017","MongoDbName": "MainConfiger"`,Under the Caches file and for`Caches.RedisConnectionString`,`Cache.MongoDBConnectionString`,`Caches.DbName`Set value for corresponding cache
