# hibernate4-memcached

Hibernate 4 Memcached Second Level Cache Implementation

## Current stable version
0.6

[ChangeLog](ChangeLog)

## Requirements
* Java 6 or higher
* Hibernate 4.2 or higher
* Tested with hibernate 4.2.12

## Features
* Supported memcached library
    * spymemcached
* Supported concurrency strategy
    * READ_ONLY
    * NONSTRICT_READ_WRITE : recommended
* Region(Namespace) support : Memcached does not have region concept, but this library supports regions.
  Refer to [Memcached Namespace](https://code.google.com/p/memcached/wiki/NewProgrammingTricks#Namespacing)
* Shortening query cache key : When you use query cache, the query cache key is too long for memcached key(max 250). So the key is shortened by MD5 + hashCode().
* Many type of memcached adapters : You can add your own memcached adapter. I may add xmemcached, couchbase adapters.

## Known Issues
* DO NOT USE Query Cache with [Hibernate Multi Tenancy](http://docs.jboss.org/hibernate/orm/4.2/devguide/en-US/html/ch16.html) [#15](../issues/15)

## Getting Started
* [Getting Started - English](GettingStarted_EN)
* [Getting Started - Korean/한국어](GettingStarted_KO)

## Detailed documentations
* [Hibernate4MemcachedRegionFactory](Hibernate4MemcachedRegionFactory)
* [SpyMemcachedAdapter](SpyMemcachedAdapter)

## Depdendency
[hibernate4memcached maven central repository](http://central.maven.org/maven2/kr/pe/kwonnam/hibernate4memcached/)

### Gradle
    kr.pe.kwonnam.hibernate4memcached:hibernate4-memcached-core:{version}
    kr.pe.kwonnam.hibernate4memcached:hibernate4-memcached-spymemcached-adapter:{version}

### Maven
    <dependency>
        <groupId>kr.pe.kwonnam.hibernate4memcached</groupId>
        <artifactId>hibernate4-memcached-core</artifactId>
        <version>{version}</version>
    </dependency>

    <dependency>
        <groupId>kr.pe.kwonnam.hibernate4memcached</groupId>
        <artifactId>hibernate4-memcached-spymemcached-adapter</artifactId>
        <version>{version}</version>
    </dependency>
