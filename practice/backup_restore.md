# 백업과 복구 검증
 
`pg_dump`로 전체 백업 → 별도 DB(`settlement_restore`)에 복구 → 원본과 같은 대조 쿼리로 7개 값 비교
 
- 측정일: 2026-11-04
- 환경: PostgreSQL 16.15 (Docker 컨테이너 `settlement-pg`, GitHub Codespaces)
## 요약
 
| 단계 | 결과 |
| --- | --- |
| 백업 (`pg_dump`) | 12 MB, 1.175초 |
| 복구 (`ON_ERROR_STOP=1`) | 1.434초, 종료 코드 0 |
| 대조 (건수 5개 + 금액 합계 2개) | 7개 값 모두 일치 |
 
## 1. 백업
 
```bash
time docker exec settlement-pg pg_dump -U postgres -d settlement -f /tmp/backup.sql
docker exec settlement-pg ls -lh /tmp/backup.sql
```
 
```
real    0m1.175s
user    0m0.021s
sys     0m0.018s
 
-rw-r--r-- 1 root root 12M Nov  4 12:53 /tmp/backup.sql
```
 
## 2. 복구용 빈 DB 준비
 
- 원본을 건드리지 않고 대조 후 사용 여부를 판단하기 위해 별도 DB에 복구
```bash
docker exec settlement-pg dropdb -U postgres settlement_restore
docker exec settlement-pg createdb -U postgres settlement_restore
```
 
## 3. 복구
 
```bash
time docker exec settlement-pg psql -q -U postgres -d settlement_restore -v ON_ERROR_STOP=1 -f /tmp/backup.sql
echo $?
```
 
```
real    0m1.434s
user    0m0.024s
sys     0m0.015s
 
0
```
 
- `ON_ERROR_STOP=1`: 오류가 나면 즉시 중단. 없으면 오류를 건너뛰고 끝까지 실행해 일부만 복구된 DB가 성공처럼 보일 수 있음
- 종료 코드 `0`: 오류 없이 끝까지 실행됨
- 시퀀스(다음 발급 id)도 원본의 최대 id로 함께 복원됨
## 4. 원본과 대조
 
두 DB에서 같은 쿼리 실행 (`\x on`: 결과를 세로로 표시)
 
```sql
\x on
SELECT
  (SELECT COUNT(*) FROM platform) AS platform,
  (SELECT COUNT(*) FROM content) AS content,
  (SELECT COUNT(*) FROM contract) AS contract,
  (SELECT COUNT(*) FROM sales_raw) AS sales_raw,
  (SELECT COUNT(*) FROM settlement) AS settlement,
  (SELECT SUM(amount) FROM sales_raw) AS sales_total,
  (SELECT SUM(settled_amount) FROM settlement) AS settled_total;
```
 
| 항목 | 원본 `settlement` | 복구본 `settlement_restore` | 일치 |
| --- | ---: | ---: | :---: |
| platform 건수 | 31 | 31 | ✅ |
| content 건수 | 350 | 350 | ✅ |
| contract 건수 | 10,850 | 10,850 | ✅ |
| sales_raw 건수 | 130,200 | 130,200 | ✅ |
| settlement 건수 | 127,512 | 127,512 | ✅ |
| 매출 합계 | 1,557,899,323.33 | 1,557,899,323.33 | ✅ |
| 정산 합계 | 994,972,671.14 | 994,972,671.14 | ✅ |
 
- 건수만으로는 행이 들어갔는지만 알 수 있음. 금액 합계까지 맞아야 값이 그대로 옮겨졌다고 판단 가능
## 참고
 
- 측정 시간에는 `docker exec` 자체 시간도 포함
- `pg_dump`는 백업 시점의 논리 백업. 운영 환경에서는 물리 백업(`pg_basebackup`)과 WAL 아카이브 기반 시점 복구(PITR)를 함께 씀
 
