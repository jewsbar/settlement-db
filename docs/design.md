# 설계: 실무 사례 → 테이블·제약
 
[정산 검증 프로젝트](https://github.com/jewsbar/settlement-validation-sql)에서 쿼리로 사후에 찾던 불일치 4유형을, DB 설계 단계에서 사전 차단하는 것이 목표

- 데이터 구조는 검증 프로젝트의 더미 데이터 기준으로 함
 
## 한눈에 보기
 
| 사례 | 핵심 설계 | 차단 시점 |
| :---: | --- | :---: |
| 1 | 매출이 플랫폼을 `platform_id`(FK)로 참조 | 적재 |
| 2 | 예외 요율 테이블 분리 + 정산서에 `applied_rate` 보관 | 정산서 생성 |
| 3 | `contract_status` `NOT NULL` + `CHECK` | 입력 |
| 4 | 작가 이름은 `author` 한 곳에만, 나머지는 `author_id`로 참조 | 적재 |
 
## 테이블
 
| 테이블 | 한 행 | 검증 프로젝트 파일 |
| --- | --- | --- |
| `platform` | 플랫폼 | platform_map |
| `author` | 작가 (계약상태 포함) | author_master |
| `title` | 작품 (기본 요율 포함) | sales |
| `title_author` | 작품 × 작가 (분배율) | sales의 author_1~9, share_1~9 |
| `rate_exception` | 작품 × 플랫폼 예외 요율 | rate_table |
| `sales_raw` | 받은 매출 원본 (수정 안 함) | sales |
| `sales` | 정규화된 매출 | sales |
| `statement_line` | 정산서 한 줄 | statement |
| `payout` | 작가별 지급 | payout |
 
```
platform ──┬──→ rate_exception ←──┐
           │                      │
           └──→ sales ←────────── title
                                  │
author ─────→ title_author ←──────┘
   │
   ├──→ statement_line
   └──→ payout
```
 
## 사례 1. 미등록 플랫폼명
 
- **설계** `sales.platform_id` `NOT NULL` + FK → `platform`

- **차단 방식** `sales_raw` → `sales`로 옮길 때 플랫폼명으로 id를 찾음. `platform`에 없는 이름은 id를 못 찾아 적재 거부

- **한계** 신규 플랫폼 수동 등록

## 사례 2. 요율 차이 묻힘
 
- **설계** 예외 요율을 `rate_exception`(작품 × 플랫폼)으로 분리하고 `statement_line`에 `applied_rate` 보관 + `UNIQUE`(정산월, 작가, 작품, 적용요율)

- **차단 방식** 같은 작품이라도 요율이 다르면 정산서가 두 줄로 나뉨 → 합계에 묻히지 않음

- **한계** 예외 요율 자체를 잘못 입력하는 것

## 사례 3. 종료 작가 정산서
 
- **설계** `author.contract_status` `NOT NULL` + `CHECK` (`'진행'`, `'종료'`)

- **차단 방식** 빈칸 입력 불가 → 계약 상태를 반드시 정하게 함

- **한계** 계약 상태 수동 점검 필요

## 사례 4. 작가명 표기 불일치
 
- **설계** 작가 이름은 `author` 한 곳에만, 나머지 테이블은 모두 `author_id`로 참조

- **차단 방식** 표기가 갈릴 자리가 없음. 원본의 변형 표기('작가 002')는 변환 때 매칭 실패로 거부

- **한계** 같은 작가를 다른 이름으로 새로 등록하는 것 (`UNIQUE`는 글자가 다르면 통과)

## 추가로 바뀌는 점
 
- 작가 1~9 열 → `title_author` 행으로 바꿈. 빈 칸을 `0`으로 채울 필요도, `UNION ALL`로 펼 필요도 없음
- 작품별 분배율 합계가 1인지는 `CHECK`로 걸 수 없음 (여러 행에 걸친 조건). 적재 후 검증 쿼리로 확인

## 남은 결정
 
- `sales_raw` → `sales` 변환을 SQL(`INSERT … SELECT` + `JOIN`)로 할지, 적재 스크립트에서 할지
- 기존 인덱스·잠금 실습을 새 스키마에서 다시 할지, README 부록으로만 남길지
 
