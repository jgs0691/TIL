# B-Tree 복합 인덱스와 컬럼 순서: 왜 선두 컬럼과 카디널리티가 중요한가

인덱스는 테이블 컬럼 값을 정렬된 구조로 따로 복사해 둔 것이다. 인덱스가 없으면 DB는 테이블 첫 행부터 끝까지 읽으며 조건에 맞는 행을 찾고(풀 테이블 스캔), 있으면 정렬된 위치에서 바로 찾는다. MySQL(InnoDB)과 PostgreSQL의 기본 인덱스가 B-Tree다.

B-Tree 인덱스는 `=`, `<`, `>`, `BETWEEN` 같은 비교와 앞부분이 고정된 `LIKE 'abc%'`를 처리한다. `LIKE '%abc'`나 `LIKE '%abc%'`처럼 와일드카드가 앞에 오면 정렬 순서를 쓸 수 없어 인덱스를 타지 않는다. 인덱스가 쿼리가 필요로 하는 컬럼을 전부 담고 있으면 테이블을 안 읽고 인덱스만으로 끝낼 수 있는데, 이런 인덱스를 커버링 인덱스라 부른다.

## B-Tree와 복합 인덱스의 정렬 방식

- B-Tree는 데이터가 바뀌어도 항상 정렬 상태를 유지한다. 루트 페이지에서 비교 결과를 따라 자식 페이지로 내려가고, 리프 페이지에서 위치를 찾는다. 노드 하나에 자식이 여러 개 달릴 수 있어서 행이 늘어도 트리 깊이는 얕게 유지된다.
- InnoDB의 인덱스 레코드는 기본 16KB 페이지의 리프 페이지에 저장된다. 페이지가 꽉 차면 노드를 분할하고, 비면 합친다.
- 복합 인덱스는 여러 컬럼 값을 이어 붙인 값을 정렬한 배열로 볼 수 있다. `(user_id, status, created_at)` 인덱스는 `user_id` 순으로, 같은 `user_id` 안에서는 `status` 순으로, 같은 `(user_id, status)` 안에서는 `created_at` 순으로 정렬된다.
- InnoDB 보조 인덱스는 인덱스 컬럼과 함께 기본 키 값도 저장한다. 기본 키가 길면 보조 인덱스도 전부 커진다.

## 왼쪽 접두사 규칙

```sql
CREATE TABLE orders (
  id BIGINT PRIMARY KEY,
  user_id BIGINT NOT NULL,
  status VARCHAR(20) NOT NULL,
  created_at DATETIME NOT NULL,
  INDEX idx_user_status_created (user_id, status, created_at)
);
```

복합 인덱스 `(col1, col2, col3)`는 `(col1)`, `(col1, col2)`, `(col1, col2, col3)`의 왼쪽 접두사로만 탐색에 쓸 수 있다. 위 인덱스 기준으로 보면 이렇다.

```sql
-- 선두 컬럼만 쓴 조건. 인덱스의 (user_id) 부분을 탄다.
SELECT * FROM orders WHERE user_id = 10;

-- 왼쪽 두 컬럼. (user_id, status)까지 탐색 범위를 좁힌다.
SELECT * FROM orders WHERE user_id = 10 AND status = 'PAID';

-- 세 컬럼 모두. user_id와 status가 등호라서 created_at 범위까지 한 구간으로 읽는다.
SELECT * FROM orders
WHERE user_id = 10 AND status = 'PAID' AND created_at >= '2027-01-01';
```

반대로 `WHERE status = 'PAID'`처럼 선두 컬럼 `user_id`가 빠진 조건은 이 인덱스로 탐색하지 못한다. MySQL 문서는 `(col1, col2, col3)` 인덱스에서 `col2`나 `col2, col3`만 쓴 조회는 leftmost prefix가 아니라서 인덱스 lookup에 못 쓴다고 적고 있다. PostgreSQL 문서도 복합 B-Tree가 인덱스 컬럼의 일부 조합 조건에 쓰이기는 하지만, 선두 컬럼에 조건이 있을 때 가장 효율적이라고 말한다.

가운데 컬럼을 건너뛴 `WHERE user_id = 10 AND created_at >= '2027-01-01'`도 마찬가지다. MySQL 문서의 예시(`index_part1='hello' AND index_part3=5`는 `index_part1='hello'` 수준으로만 최적화)처럼 `user_id` 구간까지만 탐색하고, `created_at`으로 범위를 더 줄이지 못한다. 이런 조회가 잦으면 `created_at`이 선두에 오는 인덱스를 따로 두거나 컬럼 순서를 바꿔야 한다.

PostgreSQL 19 문서에는 선두 컬럼의 값 종류가 아주 적을 때 skip scan으로 건너뛰는 경우도 적혀 있다. 다만 선두 컬럼에 서로 다른 값이 많으면 인덱스 전체를 읽어야 해서 플래너는 보통 Seq Scan을 고른다.

## 등호 조건은 앞에, 범위 조건은 뒤에

같은 컬럼 조합이라도 순서를 바꾸면 범위 조건을 쓰는 방식이 달라진다.

```sql
-- user_id, status까지 등호로 고정되고 created_at을 범위로 읽는다.
INDEX idx_user_status_created (user_id, status, created_at)

-- user_id만 등호로 고정되고 created_at을 범위로 읽는다.
INDEX idx_user_created_status (user_id, created_at, status)
```

```sql
SELECT * FROM orders
WHERE user_id = 10
  AND status = 'PAID'
  AND created_at >= '2027-01-01' AND created_at < '2027-02-01';
```

첫 번째 인덱스는 `user_id = 10 AND status = 'PAID'`인 구간 안에서 `created_at`이 정렬돼 있어 시작점과 끝점을 찾고 그 구간만 읽으면 된다. 두 번째 인덱스는 `user_id = 10` 구간 안에서 `created_at` 범위까지는 좁힐 수 있지만, 그 범위 안에서는 `status`가 날짜별로 흩어져 있다. PostgreSQL 문서 설명대로 등호 조건이 걸린 선두 컬럼들, 그리고 등호가 아닌 첫 컬럼의 부등호 조건까지만 스캔 범위를 제한한다. 그 오른쪽 컬럼 조건은 인덱스 안에서 검사되므로 테이블 방문은 줄지만, 스캔해야 하는 인덱스 구간 자체를 줄이지는 않는다.

- `BETWEEN`, `>`, `<`, `LIKE 'abc%'`는 모두 범위 조건이다. 범위 조건이 걸린 컬럼 뒤에 오는 컬럼은 범위를 좁히는 데 쓰기 어렵다.
- `IN (10, 20)`은 여러 개의 점 범위로 처리되는 것에 가까워서, 뒤 컬럼을 조건에 쓰는 경우가 있다. MySQL의 `range` 타입 예시에도 `key_part1 = 10 AND key_part2 IN (10,20,30)`가 들어간다.
- 인덱스 순서가 `ORDER BY`와 맞으면 정렬 단계를 생략할 수 있다. `idx_user_status_created`는 `WHERE user_id = ? AND status = ? ORDER BY created_at DESC` 같은 조회에서 인덱스 순서를 그대로 쓴다.

## 카디널리티와 선택도

- 카디널리티는 컬럼에 들어 있는 서로 다른 값의 가짓수다. `user_id`, `id`, 이메일처럼 값이 거의 겹치지 않으면 카디널리티가 높고, `status`('PAID', 'CANCEL'), 불리언, 성별처럼 몇 가지 값이 반복되면 낮다.
- 선택도는 전체 행 중 조건에 맞는 행이 얼마나 적은지를 뜻한다. 카디널리티가 높을수록 한 번 찾을 때 걸러지는 행이 적다.
- MySQL은 인덱스 후보가 여러 개면 가장 적은 행을 찾는(가장 선택적인) 인덱스를 고른다. 옵티마이저가 인덱스로 테이블의 너무 큰 비율을 읽어야 한다고 판단하면 풀 테이블 스캔을 고르기도 한다. `status`처럼 중복이 많은 컬럼 하나만 건 인덱스가 대표적이다. 다만 `LIMIT`으로 몇 행만 가져오는 조회라면 이때도 인덱스를 쓴다.
- 모든 컬럼에 `=` 조건이 걸린 조회만 있다면 등호 컬럼끼리의 순서는 스캔 범위 크기를 크게 바꾸지 않는다. 어느 조합까지 조건으로 쓰는지가 중요하다. `user_id`만으로 조회하는 경우가 잦다면 `user_id`를 선두에 둬야 하고, 선두에 둘 컬럼은 중복이 적을수록 걸러내는 행이 많다. 범위 조건이 붙는 컬럼은 뒤로 보낸다.
- PostgreSQL 문서는 복합 인덱스를 아껴 쓰라고 한다. 대부분은 단일 컬럼 인덱스로 충분하고, 컬럼이 3개를 넘는 인덱스는 테이블 사용 패턴이 아주 정형화된 경우가 아니면 도움이 되기 어렵다고 적고 있다.

## 쓰기 비용

인덱스는 읽기를 빠르게 하는 대신 쓰기를 느리게 한다. PostgreSQL 문서도 인덱스가 시스템 전체에 오버헤드를 더하니 신중하게 쓰라고 말한다.

- `INSERT`마다 해당 테이블의 모든 인덱스에 항목이 추가되고, `DELETE`마다 제거된다. `UPDATE`는 인덱스에 걸린 컬럼이 바뀌면 그 컬럼을 포함한 인덱스 항목을 바꿔야 한다.
- InnoDB는 순서대로(오름차순이든 내림차순이든) 인덱스 레코드가 들어오면 페이지가 약 15/16 찬 상태로 유지되지만, 무작위 순서로 들어오면 페이지가 1/2에서 15/16 사이로 흩어져 페이지 분할이 더 자주 일어난다. UUID v4처럼 무작위 값으로 기본 키를 잡으면 성능 차이가 나는 이유다.
- 인덱스도 메모리와 디스크 공간을 차지한다. 안 쓰는 인덱스는 지우고, 단일 컬럼 `(a)` 인덱스가 `(a, b)` 복합 인덱스와 겹쳐서 쓰이고 있지 않은지 확인한다.

## EXPLAIN으로 실제 사용 여부 확인

### MySQL

```sql
EXPLAIN
SELECT id, status, created_at
FROM orders
WHERE user_id = 10 AND status = 'PAID'
ORDER BY created_at DESC
LIMIT 20;
```

결과 표에서 볼 컬럼은 이 정도다.

- `type`: `ALL`이면 풀 테이블 스캔이다. `const`, `ref`, `range`면 인덱스로 행을 찾았다는 뜻이고, `index`는 인덱스 트리를 전부 스캔하는 경우다.
- `possible_keys`와 `key`: 쓸 수 있는 인덱스 후보와 실제로 고른 인덱스다. `key`가 `NULL`이면 탐색에 쓴 인덱스가 없다는 뜻이다.
- `key_len`: 인덱스 키 중 몇 번째 파트까지 썼는지 알려준다. 복합 인덱스에서 조건이 몇 컬럼에 걸쳐 쓰였는지 확인할 때 본다.
- `rows`, `filtered`: 검사할 것으로 예상하는 행 수와 조건으로 걸러지는 비율의 추정치다.
- `Extra`: `Using index`가 나오면 커버링 인덱스 스캔으로 인덱스만 읽었다는 뜻이다. `Using where`는 행을 읽은 뒤 조건을 검사했다는 뜻이고, `Using filesort`, `Using temporary`가 보이면 별도 정렬이나 임시 테이블이 생긴 것이다.

`EXPLAIN`은 옵티마이저가 생각하는 계획만 보여준다. 실제로 실행해서 걸린 시간과 행 수까지 보려면 `EXPLAIN ANALYZE`를 쓴다. MySQL의 `EXPLAIN ANALYZE`는 문장을 실제로 실행하고 항상 TREE 형식으로 예상 행 수와 실제 시간·행 수·반복 횟수를 보여준다. 실행되는 문장이므로 운영 DB의 `UPDATE`, `DELETE`에 그냥 걸지는 않는다.

### PostgreSQL

```sql
EXPLAIN ANALYZE
SELECT id, status, created_at
FROM orders
WHERE user_id = 10 AND status = 'PAID'
ORDER BY created_at DESC
LIMIT 20;
```

- `Seq Scan`은 테이블을 순차적으로 전부 읽은 것이다. `Index Scan`이나 `Bitmap Index Scan`이 보이면 인덱스를 탔다.
- `Index Only Scan`은 쿼리에 필요한 컬럼을 인덱스에서만 꺼낸 것이다(커버링). 인덱스에 없는 컬럼까지 필요하거나 가시성 확인이 필요하면 `Heap Fetches`가 생긴다.
- `Index Cond`는 인덱스를 따라가며 위치를 찾는 데 쓴 조건이고, `Filter`는 행을 읽은 뒤 거르는 조건이다. 복합 인덱스 조건이 `Index Cond`에 몇 개까지 들어갔는지 보면 된다.
- 예상 `rows`와 `actual rows`가 크게 다르면 통계가 오래됐거나 조건 추정이 틀어진 것이다. `ANALYZE`로 통계를 갱신하고 다시 본다.

앞의 `WHERE status = 'PAID'` 단독 조회를 EXPLAIN 해 보면 인덱스 대신 `Seq Scan`에 `Filter: (status = 'PAID')`가 붙는 식으로 나온다. `key`가 안 잡히면 `possible_keys`가 비었는지, 인덱스가 있지만 옵티마이저가 풀 스캔이 싸다고 판단했는지부터 나눠서 본다.

## 참고

- MySQL 8.4 Reference Manual, Multiple-Column Indexes: https://dev.mysql.com/doc/refman/8.4/en/multiple-column-indexes.html
- MySQL 8.4 Reference Manual, How MySQL Uses Indexes: https://dev.mysql.com/doc/refman/8.4/en/mysql-indexes.html
- MySQL 8.4 Reference Manual, Comparison of B-Tree and Hash Indexes: https://dev.mysql.com/doc/refman/8.4/en/index-btree-hash.html
- MySQL 8.4 Reference Manual, The Physical Structure of an InnoDB Index: https://dev.mysql.com/doc/refman/8.4/en/innodb-physical-structure.html
- MySQL 8.4 Reference Manual, EXPLAIN Statement: https://dev.mysql.com/doc/refman/8.4/en/explain.html
- MySQL 8.4 Reference Manual, EXPLAIN Output Format: https://dev.mysql.com/doc/refman/8.4/en/explain-output.html
- PostgreSQL 19 Documentation, Index Types (B-Tree): https://www.postgresql.org/docs/current/indexes-types.html
- PostgreSQL 19 Documentation, Multicolumn Indexes: https://www.postgresql.org/docs/current/indexes-multicolumn.html
- PostgreSQL 19 Documentation, Index-Only Scans and Covering Indexes: https://www.postgresql.org/docs/current/indexes-index-only-scans.html
- PostgreSQL 19 Documentation, Using EXPLAIN: https://www.postgresql.org/docs/current/using-explain.html
- PostgreSQL 19 Documentation, Indexes: https://www.postgresql.org/docs/current/indexes.html
