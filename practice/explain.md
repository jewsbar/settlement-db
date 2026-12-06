# 실행계획 비교: 복합 인덱스 전후
 
`sales_raw`(130,200행)에서 플랫폼·콘텐츠 하나의 매출 행을 찾는 쿼리를 인덱스 유무로 비교
 
- 측정일: 2026-11-04
- 환경: PostgreSQL 16.15 (Docker, GitHub Codespaces)
- 인덱스: `idx_sales_platform_content ON sales_raw (platform_id, content_id)`
```sql
EXPLAIN ANALYZE
SELECT * FROM sales_raw WHERE platform_id = 5 AND content_id = 100;
```
 
## 요약
 
| 항목 | 인덱스 있음 | 인덱스 없음 |
| --- | --- | --- |
| 접근 방식 | Bitmap Index Scan → Bitmap Heap Scan | Seq Scan |
| 읽고 버린 행 | 0 | 130,188 |
| 결과 행 | 12 | 12 |
| Execution Time | **0.066 ms** | **8.218 ms** |
 
- 인덱스가 없으면 전체를 읽고 130,188행을 버림. 있으면 해당 행이 있는 12개 페이지만 읽음 (`Heap Blocks: exact=12`)
- 실행 시간 약 124배 차이
- 예상 행 수와 실제 행 수가 같음(`rows=12`) → 적재 후 `ANALYZE`로 통계를 갱신한 결과
## 1. 인덱스 있음
 
```
 Bitmap Heap Scan on sales_raw  (cost=4.42..48.70 rows=12 width=31) (actual time=0.025..0.042 rows=12 loops=1)
   Recheck Cond: ((platform_id = 5) AND (content_id = 100))
   Heap Blocks: exact=12
   ->  Bitmap Index Scan on idx_sales_platform_content  (cost=0.00..4.41 rows=12 width=0) (actual time=0.018..0.018 rows=12 loops=1)
         Index Cond: ((platform_id = 5) AND (content_id = 100))
 Planning Time: 0.473 ms
 Execution Time: 0.066 ms
(7 rows)
```
 
## 2. 인덱스 없음
 
- 트랜잭션 안에서 인덱스를 지우고 측정한 뒤 `ROLLBACK`으로 되돌림
- 측정 중에는 테이블이 잠겨 다른 세션 조회도 막히므로 개인 환경에서만 쓴 방법
```sql
BEGIN;
DROP INDEX idx_sales_platform_content;
EXPLAIN ANALYZE
SELECT * FROM sales_raw WHERE platform_id = 5 AND content_id = 100;
ROLLBACK;
\d sales_raw   -- Indexes에 idx_sales_platform_content가 돌아온 것 확인
```
 
```
 Seq Scan on sales_raw  (cost=0.00..2977.00 rows=12 width=31) (actual time=0.140..8.200 rows=12 loops=1)
   Filter: ((platform_id = 5) AND (content_id = 100))
   Rows Removed by Filter: 130188
 Planning Time: 0.081 ms
 Execution Time: 8.218 ms
(5 rows)
```
 
## 캐시 상태에 따른 차이
 
| 항목 | 인덱스 있음 | 인덱스 없음 |
| --- | --- | --- |
| 첫 실행 | 311.479 ms | 533.522 ms |
| 두 번째 실행 | 0.066 ms | 8.218 ms |
 
- 컨테이너를 켠 직후 첫 실행은 데이터를 디스크에서 읽어 느림 (인덱스 탐색 자체는 0.961 ms)
- 비교는 양쪽 모두 캐시에 데이터가 올라온 두 번째 실행 기준
 
