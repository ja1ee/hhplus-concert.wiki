## 인덱스를 이용한 DB Query Optimization

### 📌 목차
1. [테스트 환경](#1-테스트-환경)
2. [인덱스 적용](#2-인덱스-적용)  
2.1. 인기 콘서트 조회  
2.2. 특정 날짜의 예약 가능한 콘서트 조회
---

### 1. 테스트 환경
- 서버: Spring Boot + JPA + MySQL

- 테스트 환경:
   1. 두 개의 독립된 DBMS 환경을 준비합니다
    2. 한쪽에만 인덱스를 적용합니다 (Independent Variable)
    3. 양쪽에 정확히 동일한 조건을 설정합니다:
        - 동일한 데이터
        - 동일한 쿼리
        - 동일한 DBMS 설정
        - 동일한 하드웨어 환경
   4. 이렇게 함으로써 최대한 많은 요소들을 Control Variable로 통제할 수 있습니다.

- 테스트 도구: MySQL CLI (쿼리 성능 확인)

- 테스트 내용: Index 추가 전후 Explain, 실행시간 비교

- 테스트 데이터 수:   
   1. concert_schedule = 3,650,000  
   2. reservation = 3,898,800
<br>

### 2. 인덱스 적용
#### 2.1. 인기 콘서트 조회
```sql
SELECT concert_id, COUNT(*) AS reservation_count
FROM reservation
WHERE concert_date = ?
  AND expired_at IS NULL  -- 확정된 예약만 조회
GROUP BY concert_id
ORDER BY reservation_count DESC  -- 예약이 많은 순으로 정렬
```

특정 날짜의 인기 콘서트를 조회하는 요구사항이 추가되었다고 가정하자.  
예약 테이블에서 특정 날짜의 확정된 예약 건을 조회하고, 콘서트 id별로 집계해 예약이 많은 순으로 정렬하는 쿼리이다.



**- 인덱스 적용 전**
| EXPLAIN |
| :--- |
| -&gt; Limit: 10 row\(s\)  \(actual time=**2226..2226** rows=10 loops=1\)<br/>    -&gt; Sort: reservation\_count DESC, limit input to 10 row\(s\) per chunk  \(actual time=2226..2226 rows=10 loops=1\)<br/>        -&gt; Table scan on &lt;temporary&gt;  \(actual time=2224..2225 rows=7324 loops=1\)<br/>            -&gt; Aggregate using temporary table  \(actual time=2224..2224 rows=7324 loops=1\)<br/>                -&gt; Filter: \(\(reservation.concert\_date = DATE'2024-01-01'\) and \(reservation.expired\_at is null\)\)  \(cost=353824 rows=34938\) \(actual time=3.01..2161 rows=167215 loops=1\)<br/>                    -&gt; Table scan on reservation  \(cost=353824 rows=3.49e+6\) \(actual time=**3..1857** rows=3.9e+6 loops=1\)<br/> |

where 조건을 만족하기 위해 테이블 풀스캔을 수행하고, 임시테이블을 생성해 정렬한 것을 확인할 수 있다.  
특정 날짜 하루만 조회하면 되는데 풀스캔을 하는 것은 비효율적이므로 작업 범위를 좁히기 위해 인덱스를 사용한다.  



**- 인덱스 생성**
```sql
-- concert_date, expired_at, concert_id를 하나의 복합 인덱스로 추가
CREATE INDEX idx_concert_date_expired_at_concert_id ON reservation(concert_date, expired_at, concert_id);
```
1. **concert_date**   
테스트는 2024.01.01 ~ 2024.12.31 범위의 데이터를 삽입하여 기수성 365이다.   
테이블의 전체 레코드 개수는 약 390만개이고 날짜 당 평균 약 1만건의 데이터가 조회될 것으로 예상할 수 있어 인덱스 사용 시 효율적이다.    

2. **expired_at**  
예약이 확정되면 2024-01-01 12:34:56 같은 '임시예약 만료 시간' 에서 'null' 로 데이터가 변한다.  
쿼리에서는 값이 'null'인 것만 조회하면 되므로 인덱스를 이용해 정렬 시 작업 범위를 줄일 수 있다.  
변경이 잦은 데이터라 인덱스에서 제외해보니 actual time은 **1.16..47.9** -> **9.73..583** 로 증가했다.  
추가 시 이점은 있지만 INSERT, UPDATE 작업에 따른 인덱스 관리 비용을 추정해 비교해볼 필요가 있다.  
혹은 예약이 확정된 데이터만 별도의 테이블에 추가한다면 해당 인덱스는 필요 없을 것이다.  

3. **concert_id**  
커버링 인덱스가 concert_id를 포함하고 있어 인덱스만으로 데이터를 그룹화할 수 있다.  
필요한 concert_id값만 필터링했기 때문에 예약 건수도 빠르게 계산할 수 있다.  



**- 인덱스 적용 후**
| EXPLAIN |
| :--- |
| -&gt; Limit: 10 row\(s\)  \(actual time=**66.1..66.1** rows=10 loops=1\)<br/>    -&gt; Sort: reservation\_count DESC, limit input to 10 row\(s\) per chunk  \(actual time=66.1..66.1 rows=10 loops=1\)<br/>        -&gt; Stream results  \(cost=70993 rows=1873\) \(actual time=1.2..64.8 rows=7324 loops=1\)<br/>            -&gt; Group aggregate: count\(0\)  \(cost=70993 rows=1873\) \(actual time=1.18..64.1 rows=7324 loops=1\)<br/>                -&gt; Filter: \(reservation.expired\_at is null\)  \(cost=36072 rows=349218\) \(actual time=1.16..56.5 rows=167215 loops=1\)<br/>                    -&gt; Covering index lookup on reservation using idx\_concert\_date\_expired\_at\_concert\_id \(concert\_date=DATE'2024-01-01', expired\_at=NULL\)  \(cost=36072 rows=349218\) \(actual time=**1.16..47.9** rows=167215 loops=1\)<br/> |

인덱스가 쿼리에 필요한 컬럼을 모두 포함하고 있어 **Covering index**를 사용했다.  
디스크의 레코드를 읽지 않아도 되기 때문에 랜덤 I/O가 발생하지 않아 성능이 빨라졌다.  
또한 정렬을 위해 임시테이블을 생성하지 않고 Stream results가 사용되어 성능이 크게 향상되었다.  


#### 2.2. 특정 날짜의 예약 가능한 콘서트 조회
```sql
SELECT concert_id
FROM concert_schedule
WHERE concert_date = ? AND is_open = true
```

**- 인덱스 적용 전**
| EXPLAIN |
| :--- |
| -&gt; Filter: \(\(concert\_schedule.is\_open = true\) and \(concert\_schedule.concert\_date = DATE'2024-01-01'\)\)  \(cost=373626 rows=182054\) \(actual time=17.6..1352 rows=5035 loops=1\)<br/>    -&gt; Table scan on concert\_schedule  \(cost=373626 rows=3.64e+6\) \(actual time=**17.6..1203** rows=3.65e+6 loops=1\)<br/> |


**- 인덱스 생성**
```sql
CREATE INDEX idx_concert_date_is_open ON concert_schedule(concert_date, is_open);
```
1. **concert_date**  
concert_schedule 테이블은 자주 조회되고 변경이 잦지 않기 때문에 인덱스를 사용하기에 적합하다.  
concert_date 컬럼의 기수성이 높으므로 인덱스에서 먼저 배치하는 것이 유리하다.  

2. **is_open**  
is_open은 true, false의 값만 가지므로 단독 인덱스를 사용하기 보다는 복합 인덱스가 효율적이다.  
복합 인덱스의 정렬 방식은 N번째 키 값이 N-1번째 키 값에 대해서 다시 정렬되는 것이다.  
예약 가능한 데이터만 정렬되어 작업 범위를 좁힐 수 있다.  

**- 인덱스 적용 후**
| EXPLAIN |
| :--- |
| -&gt; Index lookup on concert\_schedule using idx\_is\_open\_concert\_date \(concert\_date=DATE'2024-01-01', is\_open=true\)  \(cost=5538 rows=5035\) \(actual time=**35.9..231** rows=5035 loops=1\)<br/> |

**Index lookup**이 되어 검색 속도가 향상되었다.  
concert_schedule 테이블은 인덱스 관리 비용도 크지 않아 인덱스를 지정하는 것이 이점이 크다.  
