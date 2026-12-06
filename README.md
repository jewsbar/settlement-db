# 정산 DB 운영 실습 PostgreSQL
 
정산 구조를 단순화한 예제(플랫폼·곡·계약·매출·정산)로 PostgreSQL 운영 기본기를 실습한 개인 프로젝트
 
- 대량 적재 · 조회 · 실행계획과 인덱스 · 잠금 분석 · 백업/복구 검증을 직접 수행하고 기록
- 데이터는 generate.py로 생성한 합성 데이터 (실데이터 아님)
## 환경
 
- PostgreSQL 16.15 (Docker 컨테이너)
- GitHub Codespaces (Linux)
- Python 3 (데이터 생성)
## 스키마
 
기준 정보 테이블 3개와 거래 테이블 2개로 나눔
원본 매출(sales_raw)과 정산 결과(settlement)를 분리해 원본은 수정하지 않고 재정산과 추적이 가능하도록 함
 
```
platform ─┐
          ├─→ contract ─────────┐
content ──┤                     ├─→ settlement
          └─→ sales_raw ────────┘
```
 
주요 설계 결정
 
- 금액·요율은 `NUMERIC`(오차 없는 소수)로 저장
- `settlement.sales_id`에 `UNIQUE` 제약
- `settlement.applied_rate`에 적용 당시 요율을 보관
- 미정산 = `sales_raw`에는 있고 `settlement`에는 없는 행
## 파일
 
운영 실습 파일은 모두 `practice/` 폴더에 있음
 
| 파일 | 내용 |
|---|---|
| `schema.sql` | V1: 5개 테이블 생성 |
| `generate.py` | 합성 데이터 생성 (seed 고정, 재현 가능) |
| `load.sql` | 참조 순서대로 COPY 적재, 시퀀스 동기화, 건수 확인 |
| `V2__add_sales_index.sql` | V2: 조회 성능 개선용 복합 인덱스 |
| `queries.sql` | 미정산 조회, 미정산 내역, 월별 정산 현황 쿼리 |
| `explain.md` | 인덱스 전후 실행계획(`EXPLAIN ANALYZE`) 원문 |
| `backup_restore.md` | 백업, 별도 DB 복구, 원본 대조 기록 |
 
## 데이터
 
| 테이블 | 건수 |
|---|---|
| platform | 31 |
| content | 350 |
| contract | 10,850 |
| sales_raw | 130,200 (2025년 12개월) |
| settlement | 127,512 |
| 미정산 | 2,688 |
 
- 통화는 KRW로 통일 (환율 환산은 범위에서 제외)
- 정산 금액 반올림을 PostgreSQL `ROUND`와 같은 방식(ROUND_HALF_UP)으로 맞춤
## 수행 내용과 결과
 
### 1. 대량 적재와 건수 검증
 
- `COPY`로 참조 순서(platform, content → contract → sales_raw → settlement)대로 적재
- csv 행 수(`wc -l`)와 테이블 건수(`count(*)`)를 대조해 누락 없음 확인
- 적재 데이터를 csv로 다시 추출해 원본과 `diff` 비교 → 차이 0
- id를 직접 적재한 뒤 시퀀스가 1에 머물러 `duplicate key` 오류가 나는 것을 재현하고, `setval`로 실제 최대 id에 동기화
→ 적재 스크립트: [load.sql](practice/load.sql)
 
### 2. 조회 쿼리
 
- 미정산 조회: `NOT EXISTS`로 2,688건
- 미정산 내역: `JOIN`으로 플랫폼명·곡명을 합친 목록
- 월별 정산 현황: `LEFT JOIN` + `GROUP BY`로 월별 매출/정산 건수·금액 집계
→ 쿼리: [queries.sql](practice/queries.sql)
 
### 3. 실행계획과 인덱스
 
플랫폼×곡 조회의 실행계획을 확인하니 외래키 칸에 인덱스가 없어 전체를 읽고 있었고, 복합 인덱스를 추가
 
| | 실행계획 | 읽고 버린 행 | Execution Time |
|---|---|---|---|
| 인덱스 전 | Seq Scan | 130,188 | 8.218 ms |
| 인덱스 후 | Bitmap Index Scan | 0 | 0.066 ms |
 
```sql
CREATE INDEX idx_sales_platform_content ON sales_raw (platform_id, content_id);
```
 
→ 실행계획 원문, 캐시 상태에 따른 차이: [explain.md](practice/explain.md)
 
### 4. 트랜잭션과 잠금
 
두 세션에서 같은 정산 행을 동시에 수정하는 상황을 재현
 
- 커밋 전 변경은 다른 세션에 보이지 않음을 확인
- `pg_stat_activity`와 `pg_blocking_pids()`로 대기 중인 세션과 막고 있는 세션을 식별
- 선행 트랜잭션을 `ROLLBACK`하자 대기 세션이 즉시 진행되는 것을 확인
### 5. 백업과 복구 검증
 
| 단계 | 결과 |
|---|---|
| `pg_dump` 전체 백업 | 12 MB, 1.2초 |
| 별도 DB(`settlement_restore`)에 복구 (`ON_ERROR_STOP=1`) | 1.4초, 오류 없음 |
| 원본과 대조 (5개 테이블 건수 + 매출·정산 금액 합계) | 7개 값 모두 일치 |
 
→ 실행한 명령, 대조 쿼리와 결과: [backup_restore.md](practice/backup_restore.md)
 
## 재현 방법
 
```bash
docker run --name settlement-pg -e POSTGRES_PASSWORD=<password> -e POSTGRES_DB=settlement -d postgres:16
cd practice
python3 generate.py
docker cp . settlement-pg:/tmp/data
docker exec -it settlement-pg psql -U postgres -d settlement -f /tmp/data/schema.sql
docker exec -it settlement-pg psql -U postgres -d settlement -f /tmp/data/load.sql
docker exec -it settlement-pg psql -U postgres -d settlement -f /tmp/data/V2__add_sales_index.sql
```
 
수치는 GitHub Codespaces 기본 환경 기준이며 실행 환경에 따라 달라질 수 있음
 
