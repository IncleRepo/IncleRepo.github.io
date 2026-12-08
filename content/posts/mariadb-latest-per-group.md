+++
title = '최신 한 건을 찾는데 MariaDB는 왜 4만 행을 읽었을까?'
slug = '18'
date = 2026-12-08T09:00:00+09:00
draft = false
description = '같은 복합 인덱스에서 MAX()와 ORDER BY … LIMIT 1이 서로 다르게 실행된 이유를 예상 행 수와 실제 조회량으로 살펴봅니다.'
categories = ['데이터베이스']
tags = ['MariaDB', '복합 인덱스', '실행 계획', '쿼리 최적화']
+++

목록을 조회하는 SQL이 로컬 테스트에서 0.5초 넘게 걸렸다. 결과는 다섯 줄이었다. 이력이 아무리 많아도 항목마다 마지막 기록 하나만 가져오는 조회였고, 최신 기록을 찾는 데 필요한 인덱스도 이미 있었다.

시간이 어디에 들었는지 보려고 실행 통계를 열었다. 뜻밖에도 최신값 하나를 구하는 데 평균 43,200행을 읽고 있었다. 어떤 쿼리였는지 문서의 개정 이력을 예로 들어 살펴보자. SQL과 그림은 설명을 위해 새로 구성했고, 측정값은 로컬 테스트 결과다.

## 필요한 건 문서마다 마지막 개정판 하나다

문서를 고칠 때마다 개정 번호가 하나씩 올라간다고 하자. 이용 안내를 세 번 고쳤다면 목록에는 3판의 제목을 보여 주면 된다. 아직 초안만 있는 문서도 목록에는 남긴다.

![이용 안내에는 1판부터 3판까지 있어 3판을 고르고, 환불 안내에서는 2판을 고른다. 개정 이력이 없는 문서는 빈 값으로 남는다.](/images/posts/mariadb-latest-per-group/revisions.svg "개정 이력에서 문서 목록에 표시할 한 건을 고른다.")

SQL로도 같은 순서를 따를 수 있다. 먼저 문서별로 가장 큰 개정 번호를 구한다. 그 번호로 개정 이력을 다시 찾아 제목을 가져온다.

```sql
SELECT d.id, r.edition, r.title
FROM document AS d
LEFT JOIN revision AS r
  ON r.doc_id = d.id
 AND r.edition = (
     SELECT MAX(h.edition)
     FROM revision AS h
     WHERE h.doc_id = d.id
 )
ORDER BY d.id;
```

괄호 안의 조회는 바깥에서 읽은 `d.id`를 사용한다. 지금 읽은 문서가 이용 안내라면 이용 안내의 최종 개정 번호를 구하는 식이다. 이렇게 바깥 행의 값을 가져다 쓰는 조회를 **상관 서브쿼리**라고 한다. 개정 이력의 기본키는 `(doc_id, edition)`이므로 같은 문서 안에서는 개정 번호가 겹치지 않고 번호순으로 정렬된다.

## 인덱스를 쓰면서 어디까지 읽었을까

로컬 실험에서는 항목 다섯 개에 30일 동안 1분마다 한 건씩 이력이 쌓인 상황을 만들었다. 항목 하나에 43,200건, 모두 합하면 216,000건이다. 먼저 `EXPLAIN`으로 계획을 보니 최신값을 구하는 서브쿼리는 복합 기본키의 첫 열로 대상을 찾고 있었다. 그런데 예상 조회량은 한 번에 18,696행이었다.

실제로도 그렇게 많이 읽었을까? MariaDB에서 `SELECT` 앞에 `ANALYZE FORMAT=JSON`을 붙이면 쿼리를 실행한 뒤 예상치와 실측치를 나란히 볼 수 있다. 최신값을 찾는 부분에서 세 항목을 추렸다.

```json
{
  "rows": 18696,
  "r_rows": 43200,
  "r_loops": 15
}
```

`rows`가 실행 전 예상치라면 `r_rows`는 **한 번에 실제로 읽은 평균 행 수**다. 43,200행이면 한 항목에 쌓인 이력 전부다. 이 부분을 실행한 횟수(`r_loops`)가 15회였으니, SQL 한 번에 최신값을 찾느라 누적 648,000행을 읽었다. 전체 실행시간 약 556ms 중 약 555ms가 이 서브쿼리에서 흘렀다.

인덱스 덕분에 다른 문서의 이력까지 뒤질 필요는 없었다. 의문은 그다음이다. **한 문서 안에서 개정 번호가 이미 정렬돼 있다면 맨 끝의 번호만 읽을 수는 없을까?**

## 문서 번호를 고정하자 같은 MAX()가 다르게 실행됐다

차이를 확인하려고 서브쿼리만 떼어 냈다. `MAX()`와 인덱스는 그대로 두고, 바깥에서 받던 문서 번호를 숫자 하나로 바꿨다.

```sql
EXPLAIN
SELECT MAX(edition)
FROM revision
WHERE doc_id = 3;
```

로컬 실험에서 번호를 상수로 고정하자 실행계획에 `Select tables optimized away`가 나왔다. 여기서는 MariaDB가 최적화 단계에서 이미 최댓값을 구해, 실행 단계에서 이력을 읽으며 집계할 필요가 없어졌다는 뜻이다.

[MariaDB 공식 문서](https://mariadb.com/docs/server/ha-and-performance/optimization-and-tuning/query-optimizer/minmax-optimization#minmax-optimization-without-group-by)는 `GROUP BY` 없이 한 테이블에서 최댓값을 구할 때, 인덱스를 한 번만 찾아도 되는 조건 중 하나를 이렇게 설명한다.

> “… with a constant for all prefix parts of the key before the argument to MIN()/MAX().”

여기서 *prefix parts*는 복합 인덱스에서 **최댓값을 구할 열보다 앞에 놓인 열들**이다. 문서에 나온 예를 보면 뜻이 분명해진다. 인덱스가 `(a, b, c)` 순서라면 `MAX(c)`를 구할 때 `WHERE a=const AND b=const`로 앞의 두 열을 모두 고정한다. 그래야 인덱스에서 살펴볼 구간이 하나로 좁혀지고, 그 구간의 맨 끝에 있는 `c`가 곧 답이다.

우리 예제의 인덱스는 `(doc_id, edition)`이다. `edition` 앞에는 `doc_id` 하나뿐이므로 `WHERE doc_id = 3`이면 3번 문서 구간의 끝을 바로 찾을 수 있다. 그곳에 7판이 있다면 MariaDB는 `MAX(edition)`을 미리 구한 값 `7`로 대체한다.

원래 쿼리의 `WHERE doc_id = d.id`에서는 그 번호를 **바깥 행을 읽을 때** 받는다. 3번 문서를 처리하는 동안에는 번호가 고정돼 있어도 다음 행이 4번 문서라면 최댓값을 새로 구해야 한다. 전체 조회에 쓸 답 하나를 미리 넣어 둘 수 없는 이유다. 이번 실행계획에서 MariaDB는 그때그때 문서 번호로 인덱스 구간을 찾았고, 그 안의 개정 이력을 모두 읽어 최댓값을 계산했다.

## 최신순으로 한 건만 읽으면 어떨까

문서 번호는 여전히 바깥 조회에서 받아야 한다. 대신 각 문서의 구간에 도착한 뒤 **어디서 읽기를 멈출지** SQL에 표현할 수 있다. 가장 큰 번호를 계산하는 자리에 다음 조회를 넣었다.

```sql
SELECT h.edition
FROM revision AS h
WHERE h.doc_id = d.id
ORDER BY h.edition DESC
LIMIT 1
```

![같은 문서의 개정 번호 1부터 4까지 읽으며 최댓값을 계산한 경로와, 가장 큰 번호인 4에서 시작해 한 건만 읽고 멈춘 경로의 비교](/images/posts/mariadb-latest-per-group/index-walk.svg "같은 문서의 인덱스 구간에서 달라진 읽기 범위")

`doc_id`로 범위를 좁히면 그 안에서는 인덱스가 이미 `edition` 순서를 제공한다. 큰 번호부터 읽으면 첫 행이 곧 최신판이어서 `LIMIT 1`에서 멈출 수 있다. 이력이 없으면 서브쿼리 결과는 이전처럼 `NULL`이고, 바깥의 `LEFT JOIN` 덕분에 문서 자체는 목록에 남는다.

## 예상 행 수는 그대로였지만 실제로는 한 행만 읽었다

로컬 데이터에서 두 쿼리가 같은 다섯 행을 반환하는지 먼저 확인했다. 이어서 워밍업 후 두 쿼리를 번갈아 다섯 번씩 실행했다. 아래는 각각 전체 SQL 실행시간이 중앙값이었던 회차의 실행 통계다.

| 실행 통계 | `MAX()` | 최신순 한 건 |
| --- | ---: | ---: |
| 조회당 예상 행 수 | 18,696 | 18,696 |
| 조회당 실제 읽은 행 수 | 43,200 | **1** |
| 최신값 조회 횟수 | 15 | 15 |
| 전체 SQL 실행시간 | 556.16ms | **0.40ms** |

예상 행 수만 비교했다면 달라진 게 없어 보인다. 최신값을 찾으러 간 횟수도 15회로 같았다. 차이는 한 번 찾을 때 생겼다. 매번 한 항목의 이력을 전부 읽던 조회가 첫 행에서 끝나면서 누적 조회량이 648,000행에서 15행으로 줄었다.

다른 조회와 응답 구성까지 포함한 로컬 API에서도 차이가 났다. 요청을 하나 보냈을 때 응답시간은 약 903ms에서 26ms로, 다섯 개를 동시에 보냈을 때는 약 2.72초에서 57ms로 줄었다. 앞 표의 0.40ms는 이 가운데 최신값을 조회하는 SQL 자체에 걸린 시간이다.

## 정리

최신값 조회가 느리면 먼저 인덱스에서 **대상의 범위를 찾는 일**과 **그 안에서 마지막 값을 찾는 일**을 나눠 보자. 이번에는 앞쪽이 이미 빨랐다. 새 인덱스를 만들지 않고도 기존 인덱스의 정렬 순서를 이용해 뒤쪽의 읽기를 줄일 수 있었다.

반대로 대상이 상수로 고정된 조회에서는 `MAX()`만으로도 인덱스 끝에서 답을 구했다. 어느 SQL을 쓸지 판단할 때 결정적인 단서는 함수 이름도, 실행계획에 찍힌 인덱스 이름도 아닌 **최신값 하나를 얻기까지 실제로 읽은 행 수**였다.

## 참고 자료

- [MariaDB — MIN/MAX optimization](https://mariadb.com/docs/server/ha-and-performance/optimization-and-tuning/query-optimizer/minmax-optimization)
- [MariaDB — ANALYZE FORMAT=JSON](https://mariadb.com/docs/server/reference/sql-statements/administrative-sql-statements/analyze-and-explain-statements/analyze-format-json)
