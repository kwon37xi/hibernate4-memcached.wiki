[Hibernate4MemcachedRegionFactory](https://github.com/kwon37xi/hibernate4-memcached/blob/master/hibernate4-memcached-core/src/main/java/kr/pe/kwonnam/hibernate4memcached/Hibernate4MemcachedRegionFactory.java) is the main class of hibernate4-memcached.

### Supported concurency strategies
* `READ_ONLY`
* `NONSTRICT_READ_WRITE`

### Features
* Region(namespace) support. Refer to [Memcached Namespacing](https://code.google.com/p/memcached/wiki/NewProgrammingTricks#Namespacing).
* When entity classes are changed, hibernate4-memcached checks `serialVersionUID` of those classes and if the `serialVersionUID`s are different, it ignores cached data quietly. So you must change `serialVersionUID` when class's fields are changed or just let JVM change the `serialVersionUID`.

### configuration properties for hibernate
    hibernate.cache.use_second_level_cache=true
    hibernate.cache.use_query_cache=true
    hibernate.cache.region.factory_class=kr.pe.kwonnam.hibernate4memcached.Hibernate4MemcachedRegionFactory
    hibernate.cache.default_cache_concurrency_strategy=NONSTRICT_READ_WRITE
    hibernate.cache.region_prefix=[Cache Region Prefix]
    hibernate.cache.provider_configuration_file_resource_path=META-INF/h4m-properties.xml
    hibernate.cache.use_structured_entries=false
* `hibernate.cache.region.factory_class` : this property indicates the cache implementation class `Hibernate4MemcachedRegionFactory`
* `hibernate.cache.default_cache_concurrency_strategy` : currently only `READ_ONLY`, `NONSTRICT_READ_WRITE` supported
* `hibernate.cache.provider_configuration_file_resource_path` : optional. You can set all properties in JPA EntityManagerFactory properties(including `persistence.xml`) or SessionFactory properties or the file indicated by this property. The file must be in classpath. The property value must NOT start with `/`.

### configuration properties for Hibernate4MemcachedRegionFactory
    h4m.adapter.class=kr.pe.kwonnam.hibernate4memcached.spymemcached.SpyMemcachedAdapter
    h4m.timestamper.class=kr.pe.kwonnam.hibernate4memcached.timestamper.HibernateCacheTimestamperMemcachedImpl

* `h4m.adapter.class` indicates Memcached Adapter class. Currently there is only [SpyMemcachedAdapter](SpyMemcachedAdapter)
* `h4m.timestamper.class` indicates timestamp class. 
  * optional.
  * `kr.pe.kwonnam.hibernate4memcached.timestamper.HibernateCacheTimestamperJvmImpl` : Default timestamper when the property is missing. It uses JVM `System.currentTimeMillis()` for timestamp. Because of that it does not guarantee strictly increasing timestamp values in multiple JVM instances. It is recommended to be used with READ_ONLY and NONSTRICT_READ_WRITE.
  * `kr.pe.kwonnam.hibernate4memcached.timestamper.HibernateCacheTimestamperMemcachedImpl` : it uses memcached incr for timestamp. It can be slow because it accesses memcached every time whenever `next()` called but it guarantees strictly increasing timestamp values. It is recommended to be used with READ_WRITE.