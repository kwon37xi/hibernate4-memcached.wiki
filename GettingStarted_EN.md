# hibernate4-memcached getting started

This document is about [hibernate4-memcached implementation - Hibernate4MemcachedRegionFactory](https://github.com/kwon37xi/hibernate4-memcached/blob/master/hibernate4-memcached-core/src/main/java/kr/pe/kwonnam/hibernate4memcached/Hibernate4MemcachedRegionFactory.java) with [spymemcached adapter](https://github.com/kwon37xi/hibernate4-memcached/blob/master/hibernate4-memcached-spymemcached-adapter/src/main/java/kr/pe/kwonnam/hibernate4memcached/spymemcached/SpyMemcachedAdapter.java) which uses [KryoTranscoder](https://github.com/kwon37xi/hibernate4-memcached/blob/master/hibernate4-memcached-spymemcached-adapter/src/main/java/kr/pe/kwonnam/hibernate4memcached/spymemcached/KryoTranscoder.java).

Currently supported concurrency strategis are `READ_ONLY`, `NONSTRICT_READ_WRITE`.

## JPA/Hibernate properties
### hibernate properties
    hibernate.cache.use_second_level_cache=true
    hibernate.cache.use_query_cache=true
    hibernate.cache.default_cache_concurrency_strategy=NONSTRICT_READ_WRITE
    hibernate.cache.region.factory_class=kr.pe.kwonnam.hibernate4memcached.Hibernate4MemcachedRegionFactory
    hibernate.cache.region_prefix=[Cache Region Prefix]
    hibernate.cache.provider_configuration_file_resource_path=META-INF/h4m-properties.xml
    hibernate.cache.use_structured_entries=false

* `hibernate.cache.default_cache_concurrency_strategy` : currently only READ_ONLY, NONSTRICT_READ_WRITE supported
* `hibernate.cache.provider_configuration_file_resource_path` : optional. You can set all properties in JPA EntityManagerFactory properties(including `persistence.xml`) or SessionFactory properties or the file indicated by this property. The file must be in classpath. The property value must not start with `/`.

### Hibernate4MemcachedRegionFactory properties
    h4m.adapter.class=kr.pe.kwonnam.hibernate4memcached.spymemcached.SpyMemcachedAdapter

### SpyMemcachedAdapter Properties
    h4m.adapter.spymemcached.hosts=localhost:11211,yourhost:11211
    h4m.adapter.spymemcached.hashalgorithm=KETAMA_HASH
    h4m.adapter.spymemcached.operation.timeout.millis=5000
    h4m.adapter.spymemcached.transcoder=kr.pe.kwonnam.hibernate4memcached.spymemcached.KryoTranscoder
    h4m.adapter.spymemcached.cachekey.prefix=h4m
    h4m.adapter.spymemcached.kryotranscoder.compression.threashold.bytes=20000

* `h4m.adapter.spymemcached.hashalgorithm` : [net.spy.memcached.DefaultHashAlgorithm](https://github.com/dustin/java-memcached-client/blob/master/src/main/java/net/spy/memcached/DefaultHashAlgorithm.java) enum value.
* `h4m.adapter.spymemcached.cachekey.prefix` : optional. memcached cache key prefix.(for when you use one memcached server for many kind caches, it will help you not to conflict each caches.
* `h4m.adapter.spymemcached.kryotranscoder.compression.threashold.bytes` : [KryoTranscoder](https://github.com/kwon37xi/hibernate4-memcached/blob/master/hibernate4-memcached-spymemcached-adapter/src/main/java/kr/pe/kwonnam/hibernate4memcached/spymemcached/KryoTranscoder.java) compress data when the size of data is over this property value.

### Cache region expiry seconds properties
