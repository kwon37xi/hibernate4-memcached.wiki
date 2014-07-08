[SpyMemcachedAdapter](https://github.com/kwon37xi/hibernate4-memcached/blob/master/hibernate4-memcached-spymemcached-adapter/src/main/java/kr/pe/kwonnam/hibernate4memcached/spymemcached/SpyMemcachedAdapter.java) is an memcached connection adapter implementation for [spymemcached](https://code.google.com/p/spymemcached/).

### configuration properties for SpyMemcachedAdapter
    h4m.adapter.spymemcached.hosts=memcachedhost:11211
    h4m.adapter.spymemcached.hashalgorithm=KETAMA_HASH
    h4m.adapter.spymemcached.operation.timeout.millis=5000
    h4m.adapter.spymemcached.transcoder=kr.pe.kwonnam.hibernate4memcached.spymemcached.KryoTranscoder
    h4m.adapter.spymemcached.cachekey.prefix=h4m
    h4m.adapter.spymemcached.auth.generator=kr.pe.kwonnam.hibernate4memcached.spymemcached.authdescriptorgenerator.PlainAuthDescriptorGenerator
    h4m.adapter.spymemcached.auth.waittime.millis=1000

* `h4m.adapter.spymemcached.hosts` indicates memcached server `host:port,host2:port,...`. You can set many hosts separated with `,`.
* `h4m.adapter.spymemcached.hashalgorithm` [net.spy.memcached.DefaultHashAlgorithm](https://github.com/dustin/java-memcached-client/blob/master/src/main/java/net/spy/memcached/DefaultHashAlgorithm.java) enum value.
* `h4m.adapter.spymemcached.operation.timeout.millis` : operation timeout in milliseconds.
* `h4m.adapter.spymemcached.transcoder` : spymemcached object transcoder implementation class name. Currently only `kr.pe.kwonnam.hibernate4memcached.spymemcached.KryoTranscoder` supported.
* `h4m.adapter.spymemcached.cachekey.prefix` : optional. memcached cache key prefix.(for when you use one memcached server for many kind caches, it will help you not to conflict each caches.
* `h4m.adapter.spymemcached.auth.generator` : optional. When authentication needed, set this property with [AuthDescriptorGenerator](https://github.com/kwon37xi/hibernate4-memcached/blob/master/hibernate4-memcached-spymemcached-adapter/src/main/java/kr/pe/kwonnam/hibernate4memcached/spymemcached/AuthDescriptorGenerator.java) implementation class name. Currently only [PlainAuthDescriptorGenerator](https://github.com/kwon37xi/hibernate4-memcached/blob/master/hibernate4-memcached-spymemcached-adapter/src/main/java/kr/pe/kwonnam/hibernate4memcached/spymemcached/authdescriptorgenerator/PlainAuthDescriptorGenerator.java) supported.
* `h4m.adapter.spymemcached.auth.waittime.millis` : optional. Authentication wait timeout in milliseconds.

### configuration properties for KryoTranscoder
[KryoTranscoder](https://github.com/kwon37xi/hibernate4-memcached/blob/master/hibernate4-memcached-spymemcached-adapter/src/main/java/kr/pe/kwonnam/hibernate4memcached/spymemcached/KryoTranscoder.java) is currently only supported spymemcached transcoder. You can make your own transcoder.

    