# hibetnate4-memcached 시작하기
여기서는 spymemcached-adapter를 기준으로 가장 빠르게 설정하는 방법을 공유한다. JPA를 중심으로 설명한다.

hibernate4-memcached는 Cache Region(Namespace) 개념을 지원하기 때문에 Region Expire가 올바르게 작동하며(다른 대분분의 memcached 구현체는 Region Expire가 안됨), 분산 캐시 사용시 Entity Class에 구조 변경이 있으면 `serialVersionUID` 값을 비교하여 버전 변경시 캐시가 없은 것으로 간주하고 캐시를 재생성하게 처리되어 있다(이 처리가 없으면 Entity Class 버전 변경시 오류 발생).

## Maven/Gradle 의존성 추가
[Home](Home) 위키 페이지의 Dependency를 기준으로 Maven/Gradle 등에 의존성을 추가한다.

## Hibernate/JPA 설정

## Entity에 적용

## Query에 적용
