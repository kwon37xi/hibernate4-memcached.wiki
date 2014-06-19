# hibetnate4-memcached 시작하기
여기서는 spymemcached-adapter를 기준으로 가장 빠르게 설정하는 방법을 공유한다. JPA를 중심으로 설명한다.

hibernate4-memcached는 Cache Region(Namespace) 개념을 지원하기 때문에 Region eviction이 올바르게 작동하며(다른 대분분의 memcached 구현체는 Region Eviction이 안 됨), 분산 캐시 사용시 Entity Class에 구조 변경이 있으면 `serialVersionUID` 값을 비교하여 버전 변경시 캐시가 없은 것으로 간주하고 캐시를 재생성하게 처리되어 있다(이 처리가 없으면 Entity Class 버전 변경시 오류 발생).

## Maven/Gradle 의존성 추가
[Home](Home) 위키 페이지의 Dependency를 기준으로 Maven/Gradle 등에 의존성을 추가한다.

## JPA/Hibernate 설정
JPA EntityManagerFactory(`persistence.xml`) 혹은 Hibernate SessionFactory에 프라퍼티를 다음과 같이 설정한다.

### Hibernate Properties
모든 Hibernate 프라퍼티의 키는 [org.hibernate.cfg.AvailableSettings](http://docs.jboss.org/hibernate/stable/core/javadocs/org/hibernate/cfg/AvailableSettings.html)에서 상수로 존재한다.

    hibernate.cache.use_second_level_cache=true
    hibernate.cache.use_query_cache=true
    hibernate.cache.default_cache_concurrency_strategy=NONSTRICT_READ_WRITE
    hibernate.cache.region.factory_class=kr.pe.kwonnam.hibernate4memcached.Hibernate4MemcachedRegionFactory
    hibernate.cache.region_prefix=[원하는 Cache Region Prefix]
    hibernate.cache.provider_configuration_file_resource_path=META-INF/h4m-properties.xml
    hibernate.cache.use_structured_entries=false

* `hiberante.cache.region_prefix` : 만약 하나의 Memcached 서버군에서 여러 종류의 JPA PersistenceUnit(혹은 여러 종류의 Hibernate Session Factory)가 존재할 때 서로 다른 region_prefix를 지정해주어 키가 겹치지 않도록 한다.
* `hibernate.cache.provider_configuration_file_resource_path`는 각 캐시 Region별 만료(expiry) 시간 정보를 넣는 Hibernate4Memcached용 설정파일을 지정한다. 이 파일은 Class Path에서 읽어오며, 맨 처음 시작을 **`/`로 하면 안된다**.

### Hibernate4Memcached Properties
프라퍼티 키는 `kr.pe.kwonnam.hibernate4memcached.Hibernate4MemcachedRegionFactory`에 상수로 존재한다.

    h4m.adapter.class=kr.pe.kwonnam.hibernate4memcached.spymemcached.SpyMemcachedAdapter

### SpyMemcachedAdapter Properties
프라퍼티 키는 `kr.pe.kwonnam.hibernate4memcached.spymemcached.SpyMemcachedAdapter`에 상수로 존재한다.

    h4m.adapter.spymemcached.hosts=localhost:11211,yourhost:11211
    h4m.adapter.spymemcached.hashalgorithm=KETAMA_HASH
    h4m.adapter.spymemcached.operation.timeout.millis=5000
    h4m.adapter.spymemcached.transcoder=kr.pe.kwonnam.hibernate4memcached.spymemcached.KryoTranscoder
    h4m.adapter.spymemcached.cachekey.prefix=h4m
    h4m.adapter.spymemcached.kryotranscoder.compression.threashold.bytes=20000

* `h4m.adapter.spymemcached.hosts` : memcached 서버접속정보를 쉼표로 나열
* `h4m.adapter.spymemcached.hashalgorithm` : [net.spy.memcached.DefaultHashAlgorithm](https://github.com/dustin/java-memcached-client/blob/master/src/main/java/net/spy/memcached/DefaultHashAlgorithm.java) enum 값
* `h4m.adapter.spymemcached.operation.timeout.millis` : Memcached Operation timeout in milliseconds
* `h4m.adapter.spymemcached.transcoder` : spymemcached 객체 직렬화/역직렬화 transcoder
* `h4m.adapter.spymemcached.cachekey.prefix` : 캐시 키 생성시 맨 앞에 붙일 prefix. 생략 가능.
* `h4m.adapter.spymemcached.kryotranscoder.compression.threashold.bytes` : KryoTranscoder는 Lz4로 압축을 하는데, 여기서 지정한 bytes 이상이어야 압축을 수행한다. 그렇지 않으면 압축하지 않은 상태로 데이터 저장.

## Entity에 적용

## Query에 적용
