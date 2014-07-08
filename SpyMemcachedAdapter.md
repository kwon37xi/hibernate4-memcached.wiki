[SpyMemcachedAdapter](https://github.com/kwon37xi/hibernate4-memcached/blob/master/hibernate4-memcached-spymemcached-adapter/src/main/java/kr/pe/kwonnam/hibernate4memcached/spymemcached/SpyMemcachedAdapter.java) is an memcached connection adapter implementation for [spymemcached](https://code.google.com/p/spymemcached/).

### configuration properties SpyMemcachedAdapter
    h4m.adapter.spymemcached.hosts=memcachedhost:11211
    h4m.adapter.spymemcached.hashalgorithm=KETAMA_HASH
    h4m.adapter.spymemcached.operation.timeout.millis=5000
    h4m.adapter.spymemcached.transcoder=kr.pe.kwonnam.hibernate4memcached.spymemcached.KryoTranscoder
    h4m.adapter.spymemcached.cachekey.prefix=h4m
    h4m.adapter.spymemcached.auth.generator=kr.pe.kwonnam.hibernate4memcached.spymemcached.authdescriptorgenerator.PlainAuthDescriptorGenerator
    h4m.adapter.spymemcached.auth.waittime.millis=1000

