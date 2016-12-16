**This step is optional if caching is not required.**

Currently caching is only used for the LD endpoint. If redis is not online, the endpoint will just calculate LD from scratch instead of trying to retrieve it from the cache (but will be a little slower.) 

## Download redis

https://redis.io/download

## Compiling redis

Straight forward make/make install. Change prefix and install elsewhere with: 

```
PREFIX=/your/path; make install
```

## Running redis

Currently redis is running in `/data/redis/bin/` on portaldev. The config file `redis.conf` is in that same directory. To start the server, just do: 

```
./redis-server redis.conf
```

The main changes in the config file are: 

```
maxmemory 5g
maxmemory-policy allkeys-lru
```

This basically just forces redis to start ejecting the oldest keys once the max memory limit has been reached. 

Note that redis complains about transparent huge pages not being disabled. So far this hasn't been an issue in practice, and apparently is only problematic when using jemalloc (for some reason, on our system, redis seems to default to using malloc from libc.) For future reference, you can apparently forcefully disable jemalloc by tacking on USE_JEMALLOC=no when running make. 