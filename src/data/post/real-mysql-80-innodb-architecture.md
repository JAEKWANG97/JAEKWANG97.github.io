---
title: 'InnoDB는 한 행을 어떻게 읽고 저장할까?'
publishDate: 2026-12-07T20:45:00+09:00
draft: false
tableOfContents: true
tags:
  - mysql
  - innodb
  - database
  - real-mysql
excerpt: '《Real MySQL 8.0》 4.2절 읽기. 인덱스, 잠금, MVCC, 버퍼 풀과 장애 복구의 관계를 정리합니다.'
---

책에서는 `member` 테이블의 12번 회원 지역을 서울에서 경기로 바꿉니다.

```sql
UPDATE member SET m_area = '경기' WHERE m_id = 12;
```

`UPDATE`가 끝난 직후 InnoDB가 가진 새 값은 경기입니다. 같은 순간, 다른 세션의 일반 조회는 서울을 볼 수 있고 데이터 파일에도 서울이 남아 있을 수 있습니다. **행을 변경하는 시점, 다른 세션에 그 변경이 보이는 시점, 데이터 파일에 페이지가 쓰이는 시점이 따로 움직입니다.** 《Real MySQL 8.0》 1권 4.2절은 이 과정에 관여하는 구조를 4.2.1부터 4.2.13까지 다룹니다.

## 행 찾기와 외래 키

### 4.2.1 기본 키로 행을 찾는다

클러스터 인덱스는 리프에 행 데이터를 저장합니다. InnoDB의 기본 키 인덱스가 이 역할을 맡습니다. 위 쿼리에서는 `m_id`가 12인 리프를 찾아 행을 수정할 수 있습니다.

보조 인덱스는 인덱스로 지정한 열과 행의 기본 키를 저장합니다. 책의 `ix_area`에서 지역으로 검색할 때는 기본 키를 함께 얻습니다. 행의 다른 열이 필요하면 그 기본 키로 클러스터 인덱스를 한 번 더 찾습니다. [MySQL 8.0 클러스터·보조 인덱스](https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html)

### 4.2.2 외래 키 검사는 다른 테이블도 본다

외래 키가 있으면 행을 바꾸는 과정에서 연결된 부모나 자식의 행을 확인합니다. InnoDB는 검사한 인덱스 레코드에 공유 잠금을 걸 수 있습니다. 그래서 한 테이블을 바꾸는 쿼리도 연결된 테이블의 잠금을 기다릴 수 있습니다.

`foreign_key_checks`를 다시 켜면 앞으로의 검사가 재개됩니다. 검사를 꺼 둔 동안 생긴 관계 오류는 직접 찾아 정리해야 합니다. [MySQL 8.0 외래 키](https://dev.mysql.com/doc/refman/8.0/en/create-table-foreign-keys.html) · [문장별 잠금](https://dev.mysql.com/doc/refman/8.0/en/innodb-locks-set.html)

## 동시에 읽고 쓰기

### 4.2.3 MVCC는 조회에 보여 줄 버전을 고른다

지역을 경기로 바꾸면 버퍼 풀의 행이 먼저 갱신됩니다. 변경을 확정하기 전 다른 세션의 `READ COMMITTED` 조회에는 서울이 보입니다. InnoDB는 조회가 볼 수 있는 변경을 **읽기 뷰**로 판단합니다. 이전 값이 필요하면 **언두 로그**를 써서 이전 행 버전을 만듭니다.

<figure>
  <img src="/images/real-mysql-80-innodb-architecture/mvcc.webp" alt="커밋 전에 버퍼 풀에는 경기, 언두 로그에는 서울이 있다. READ COMMITTED의 조회 결과는 서울이다." width="1536" height="1024" loading="lazy" decoding="async" />
  <figcaption>인쇄본 101~103쪽의 12번 회원 예제를 다시 그린 도식.</figcaption>
</figure>

### 4.2.4 일반 SELECT는 행 잠금이 풀릴 때까지 기다릴 필요가 없다

`READ COMMITTED`와 `REPEATABLE READ`의 일반 `SELECT`는 필요한 버전을 찾아 진행할 수 있습니다. 다른 트랜잭션이 현재 행에 쓰기 잠금을 걸고 있어도 위의 서울을 읽을 수 있는 이유입니다.

`READ COMMITTED`는 일반 조회마다 새 읽기 뷰를 만듭니다. 보통의 `START TRANSACTION`에서 `REPEATABLE READ`는 첫 일관된 읽기가 만든 뷰를 같은 트랜잭션의 일관된 읽기에 계속 사용합니다. [MySQL 8.0 일관된 읽기](https://dev.mysql.com/doc/refman/8.0/en/innodb-consistent-read.html)

### 4.2.5 데드락이 나면 한 작업을 되돌린다

각 트랜잭션이 상대방이 가진 잠금을 기다리면 대기가 고리를 이룹니다. InnoDB는 이런 데드락을 감지하면 트랜잭션 하나를 롤백해 잠금을 풉니다. 일반적으로 삽입·수정·삭제한 행이 적은 쪽을 고르려 합니다.

`innodb_deadlock_detect`를 끄면 InnoDB 행 잠금 대기는 `innodb_lock_wait_timeout`에 도달했을 때 시간 초과로 끝날 수 있습니다. [MySQL 8.0 데드락 감지](https://dev.mysql.com/doc/refman/8.0/en/innodb-deadlock-detection.html)

## 버퍼 풀과 장애 복구

### 4.2.6 재시작하면 빠진 변경을 다시 적용한다

InnoDB는 비정상 종료 뒤 재시작할 때 리두 로그를 확인합니다. 체크포인트부터 읽어 데이터 페이지에 빠진 변경을 적용한 뒤, 커밋하기 전에 끊긴 작업은 언두 로그로 되돌립니다. 일부만 기록된 페이지는 아래의 더블 라이트 사본으로 복원할 수 있습니다.

파일 손상 때문에 자동 복구를 마치기 어려운 경우도 있습니다. `innodb_force_recovery`는 일부 단계를 건너뛰어 서버를 띄우고 읽을 수 있는 데이터를 꺼내는 비상 설정입니다. [MySQL 8.0 장애 복구](https://dev.mysql.com/doc/refman/8.0/en/innodb-recovery.html) · [강제 복구](https://dev.mysql.com/doc/refman/8.0/en/forcing-innodb-recovery.html)

<details>
<summary>강제 복구 1~6단계</summary>

| 값 | 추가로 적용되는 동작 |
| --- | --- |
| 1 | 손상된 페이지나 인덱스 레코드를 지나가며 읽기를 시도합니다. |
| 2 | 메인 스레드와 퍼지 스레드의 실행을 건너뜁니다. |
| 3 | 장애 때 미완료 상태였던 트랜잭션의 롤백을 생략합니다. |
| 4 | 체인지 버퍼 병합과 테이블 통계 계산을 생략합니다. |
| 5 | 시작할 때 언두 로그를 읽는 작업을 생략하고, 미완료 트랜잭션도 커밋된 것처럼 처리합니다. |
| 6 | 리두 로그의 변경 적용을 생략합니다. |

높은 값은 낮은 값의 동작을 포함합니다. 강제 복구에서 읽히는 데이터는 덤프를 떠서 새 인스턴스로 옮길 수 있습니다. 이 절의 단계는 장애 때 무엇을 건너뛰는지 이해하는 데 사용합니다.

</details>

### 4.2.7 버퍼 풀은 읽은 페이지와 바뀐 페이지를 둔다

InnoDB는 행이 담긴 **페이지**를 디스크에서 메모리로 읽어 옵니다. 이미 메모리에 있는 페이지는 다시 읽을 때 쓰고, 여러 변경이 같은 페이지에 쌓이면 모아서 파일에 기록할 수 있습니다.

#### 4.2.7.1 크기 설정과 4.2.7.2 구조

버퍼 풀의 크기는 `innodb_buffer_pool_size`로 정합니다. 같은 서버에서 운영체제와 다른 작업이 쓸 메모리도 남겨 둡니다. MySQL 8.0은 버퍼 풀을 여러 인스턴스로 나눌 수 있고, 크기를 조정할 때는 각 인스턴스 안의 청크 크기를 단위로 사용합니다. 전체 크기는 **청크 크기 × 인스턴스 수**의 배수로 맞춥니다.

| 목록 | 관리하는 것 |
| --- | --- |
| Free 리스트 | 새 페이지를 넣을 빈자리 |
| LRU 리스트 | 메모리에 올라온 페이지와 내보낼 순서 |
| 플러시 리스트 | 변경 후 데이터 파일에 아직 쓰지 않은 더티 페이지 |

새로 읽은 페이지는 LRU의 중간에 먼저 넣습니다. 이후 접근 시점에 따라 자주 쓰는 영역으로 이동합니다. 이 방식은 한 번 읽고 지나가는 페이지가 기존에 자주 쓰던 페이지를 몰아내는 일을 줄입니다. [MySQL 8.0 버퍼 풀](https://dev.mysql.com/doc/refman/8.0/en/innodb-buffer-pool.html) · [크기 조정](https://dev.mysql.com/doc/refman/8.0/en/innodb-buffer-pool-resize.html)

#### 4.2.7.3 리두 로그의 공간은 재사용한다

오래된 리두 로그 공간을 다시 쓰려면 그 로그가 기록한 변경이 데이터 파일에 반영돼 있어야 합니다. 관련 페이지가 반영되면 **체크포인트**가 앞으로 이동할 수 있습니다. 현재 리두 로그 위치와 체크포인트 위치의 차이가 **체크포인트 에이지**입니다.

책의 버퍼 풀 100 GB·리두 로그 100 MB 예에서는 메모리에 여유가 있어도 리두 로그 공간이 먼저 빠듯해질 수 있습니다. 이때 오래된 더티 페이지를 파일에 기록해야 로그 공간을 더 쓸 수 있습니다. [MySQL 8.0 체크포인트](https://dev.mysql.com/doc/refman/8.0/en/innodb-checkpoints.html)

<figure>
  <img src="/images/real-mysql-80-innodb-architecture/buffer-pool-redo.webp" alt="버퍼 풀 100 GB, 리두 로그 100 MB. 더티 페이지를 기록한 뒤 체크포인트를 전진시켜 로그 공간을 다시 쓴다." width="1536" height="1024" loading="lazy" decoding="async" />
  <figcaption>인쇄본 112~113쪽의 버퍼 풀·리두 로그 용량 예제.</figcaption>
</figure>

#### 4.2.7.4 두 플러시가 만드는 빈자리

**플러시 리스트 플러시**는 오래된 변경을 데이터 파일에 남겨 리두 로그 공간을 다시 쓸 수 있게 합니다. **LRU 플러시**는 내보낼 페이지가 더티 상태일 때 파일에 써서 메모리 빈자리를 확보합니다. 적응형 플러시는 리두가 쌓이는 속도와 더티 페이지 상태를 보고 쓰기 속도를 조정합니다. [MySQL 8.0 버퍼 풀 플러싱](https://dev.mysql.com/doc/refman/8.0/en/innodb-buffer-pool-flushing.html)

#### 4.2.7.5 재시작 뒤 버퍼 풀 채우기와 4.2.7.6 상태 확인

InnoDB는 `ib_buffer_pool`에 다시 읽을 테이블스페이스와 페이지 번호를 남길 수 있습니다. 재시작하면 그 목록을 보고 실제 페이지를 데이터 파일에서 읽어 메모리를 채웁니다.

`INNODB_BUFFER_PAGE`와 `INNODB_BUFFER_PAGE_LRU`는 메모리에 올라온 개별 페이지를 확인할 때 사용하는 뷰입니다. 버퍼 풀이 큰 서버에서 전체 페이지를 살피는 조회는 비용이 커질 수 있습니다. 인덱스별 페이지 수는 `INNODB_CACHED_INDEXES`에서 확인할 수 있습니다. [MySQL 8.0 버퍼 풀 미리 채우기](https://dev.mysql.com/doc/refman/8.0/en/innodb-preload-buffer-pool.html) · [캐시된 인덱스](https://dev.mysql.com/doc/refman/8.0/en/information-schema-innodb-cached-indexes-table.html)

### 4.2.8 더블 라이트는 일부만 쓰인 페이지를 복원한다

책의 그림 4.15에서는 A와 B 페이지는 정상적으로 쓰였고 C 페이지를 쓰는 도중 장애가 납니다. 페이지 일부만 갱신되면 그 상태에서 복구를 계속하기 어렵습니다. 더블 라이트의 복구 모드에서는 최종 위치에 쓰기 전에 온전한 사본을 따로 둡니다. 재시작할 때 C를 그 사본으로 복원하고, 빠진 변경은 리두 로그로 적용할 수 있습니다.

MySQL 8.0.20부터 더블 라이트 사본은 별도 파일에 저장합니다. [MySQL 8.0 더블 라이트](https://dev.mysql.com/doc/refman/8.0/en/innodb-doublewrite-buffer.html)

<figure>
  <img src="/images/real-mysql-80-innodb-architecture/doublewrite.webp" alt="C 페이지 사본을 먼저 남긴 뒤 데이터 파일을 쓴다. C 쓰기가 중간에 끊기면 정상 사본으로 복원한다." width="1536" height="1024" loading="lazy" decoding="async" />
  <figcaption>인쇄본 120~122쪽의 C 페이지 복구 과정을 다시 그린 도식.</figcaption>
</figure>

## 언두와 리두가 남는 시간

### 4.2.9 커밋 뒤에도 언두 로그가 남는다

언두 로그는 변경을 취소할 때와 예전 행 버전을 읽을 때 사용합니다. 변경한 트랜잭션이 끝났어도 다른 읽기 뷰가 예전 버전을 필요로 하면 InnoDB는 관련 언두 로그를 보관합니다. 필요 없는 기록은 **퍼지(purge)**가 정리합니다.

#### 4.2.9.1 언두 모니터링과 4.2.9.2 파일 관리

`SHOW ENGINE INNODB STATUS`의 `History list length`는 퍼지를 기다리는 언두 로그 목록의 길이입니다. 증가할 때는 쓰기가 몰렸는지, 오래 열린 트랜잭션이 예전 값을 계속 필요로 하는지 함께 볼 수 있습니다.

언두 로그를 담는 파일 공간은 **언두 테이블스페이스**입니다. MySQL 8.0은 초기화할 때 기본 공간 두 개를 만듭니다. 8.0.14부터 실행 중에도 추가할 수 있습니다. 퍼지가 정리한 자리는 파일 안에서 다시 쓸 수 있고, 파일 크기를 줄이려면 별도 축소 과정이 필요합니다. [MySQL 8.0 퍼지 설정](https://dev.mysql.com/doc/refman/8.0/en/innodb-purge-configuration.html) · [언두 테이블스페이스](https://dev.mysql.com/doc/refman/8.0/en/innodb-undo-tablespaces.html)

### 4.2.10 체인지 버퍼는 보조 인덱스 변경을 모아 둔다

고쳐야 할 보조 인덱스 페이지가 버퍼 풀에 없으면 디스크에서 먼저 읽어야 합니다. 조건에 맞는 변경은 **체인지 버퍼**에 적어 둘 수 있습니다. 페이지를 나중에 읽거나 백그라운드에서 병합할 때 그 변경을 합칩니다.

대표 대상은 중복을 허용하는 보조 인덱스입니다. 유니크 인덱스에서 중복 검사를 수행할 때는 같은 값이 있는지 갱신 시점에 확인해야 합니다. [MySQL 8.0 체인지 버퍼](https://dev.mysql.com/doc/refman/8.0/en/innodb-change-buffer.html)

### 4.2.11 리두 로그와 로그 버퍼는 저장 시점이 다르다

**리두 로그**는 장애 뒤 페이지 변경을 다시 적용하는 기록입니다. **로그 버퍼**는 리두를 파일에 쓰기 전에 메모리에 잠시 모아 두는 공간입니다. InnoDB는 바뀐 페이지를 데이터 파일에 쓰기 전에 그 변경에 필요한 리두를 먼저 저장합니다. 이 순서가 **WAL**입니다.

`innodb_flush_log_at_trx_commit`으로 커밋할 때 리두를 언제 쓰고 동기화할지 정합니다. 동기화는 파일에 쓴 기록을 저장 장치까지 전달하는 단계입니다.

| 설정값 | 리두를 파일에 쓰는 시점 | 저장 장치에 동기화하는 시점 |
| --- | --- | --- |
| `1` · 기본값 | 커밋 과정 | 커밋 과정 |
| `0` | 주기적으로 | 주기적으로 |
| `2` | 커밋 과정 | 주기적으로 |

`2`에서 리두 동기화와 해당 페이지의 플러시가 모두 이루어지기 전에 정전이 나면, 커밋한 변경도 복구에서 빠질 수 있습니다. MySQL 8.0.30부터는 리두 공간 크기를 `innodb_redo_log_capacity`로 확인합니다. [MySQL 8.0 리두 로그](https://dev.mysql.com/doc/refman/8.0/en/innodb-redo-log.html) · [커밋 시 저장 설정](https://dev.mysql.com/doc/refman/8.0/en/innodb-parameters.html#sysvar_innodb_flush_log_at_trx_commit)

#### 4.2.11.1 리두 로그 아카이빙과 4.2.11.2 로그 비활성화

데이터 파일을 복사하는 동안에도 변경은 계속 들어올 수 있습니다. 쓰기가 빠르면 백업 도구가 읽기 전에 리두 로그의 오래된 공간을 다시 쓰게 됩니다. **아카이빙**은 그 기간에 필요한 리두를 별도 파일로 남깁니다.

MySQL 8.0.21부터 새 인스턴스에 대량으로 데이터를 넣을 때 리두와 더블 라이트 쓰기를 줄이는 모드도 있습니다. 이 모드에서 비정상 종료하면 복구에 필요한 기록이 부족할 수 있으므로, 데이터 적재가 끝난 뒤 리두를 다시 켜서 사용합니다. [MySQL 8.0 리두 아카이빙과 비활성화](https://dev.mysql.com/doc/refman/8.0/en/innodb-redo-log.html)

## 검색 최적화와 엔진 비교

### 4.2.12 어댑티브 해시 인덱스는 자주 찾는 페이지를 기억한다

B-tree에서 자주 반복하는 검색을 보면 InnoDB가 키의 앞부분을 해시로 구성해 해당 페이지에 바로 접근할 수 있습니다. 대상은 버퍼 풀에서 자주 찾는 페이지입니다. 페이지가 메모리에서 빠지면 관련 항목도 정리됩니다.

`SHOW ENGINE INNODB STATUS`에서 초당 해시 검색 수와 일반 인덱스 검색 수를 볼 수 있습니다. 해시 항목을 만들고 정리하는 비용, 내부 잠금 대기도 함께 고려합니다. [MySQL 8.0 어댑티브 해시 인덱스](https://dev.mysql.com/doc/refman/8.0/en/innodb-adaptive-hash.html)

### 4.2.13 InnoDB, MyISAM, MEMORY 비교

| 엔진 | 쓰기 잠금 단위 | 트랜잭션 | 정상 재시작 뒤 행 데이터 |
| --- | --- | --- | --- |
| InnoDB | 행 | 지원 | 유지 |
| MyISAM | 테이블 | 비트랜잭션 | 유지 |
| MEMORY | 테이블 | 비트랜잭션 | 비워짐 |

MEMORY는 메모리에 데이터를 두고, 같은 테이블에 동시에 쓰는 작업은 테이블 단위 잠금의 영향을 받습니다. InnoDB는 서로 다른 행을 잠그고 쓰는 작업을 동시에 처리할 수 있습니다. MySQL 8.0이 쿼리 처리 중 만드는 내부 메모리 임시 테이블의 기본 엔진은 TempTable입니다. [MySQL 8.0 스토리지 엔진](https://dev.mysql.com/doc/refman/8.0/en/storage-engines.html) · [내부 임시 테이블](https://dev.mysql.com/doc/refman/8.0/en/internal-temporary-tables.html)

## 참고 자료

- 백은빈·이성욱, 《Real MySQL 8.0》 1권, 위키북스, 4.2절, 인쇄본 98~142쪽 상단. [출판사 도서 소개](https://wikibook.co.kr/realmysql801/)
- [MySQL 8.0 Reference Manual · InnoDB Storage Engine](https://dev.mysql.com/doc/refman/8.0/en/innodb-storage-engine.html)
