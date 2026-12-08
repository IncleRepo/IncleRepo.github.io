+++
title = '최신 한 건을 찾는데 MariaDB는 왜 4만 행을 읽었을까?'
slug = '18'
date = 2026-12-08T09:00:00+09:00
draft = false
description = '같은 복합 인덱스에서 MAX()와 ORDER BY … LIMIT 1이 서로 다르게 실행된 이유를 예상 행 수와 실제 조회량으로 살펴봅니다.'
categories = ['데이터베이스']
tags = ['MariaDB', '복합 인덱스', '실행 계획', '쿼리 최적화']
+++

최근 서버 모니터링 화면을 개발하다가 느린 조회 하나를 만났다. 서버마다 마지막으로 수집한 CPU 사용률을 한 줄씩 보여 주는 기능이었다. 로컬에서 서버 다섯 대의 이력을 넣고 돌려 보니, 다섯 줄을 가져오는 SQL에만 0.5초가 넘게 걸렸다.

처음엔 인덱스부터 확인했다. 서버별로 기록이 모여 있고 그 안에서는 수집 시각순으로 정렬돼 있었다. 최신 기록을 찾기에 알맞아 보였다. 그런데 실행 통계를 보니 서버 한 대의 최신 시각을 구하는 데 평균 43,200행을 읽고 있었다.

## 화면에 필요한 건 서버마다 마지막 측정값 하나다

서버 A의 마지막 CPU 사용률은 10시 3분에 들어온 42%다. B는 10시 1분에 18%를 보낸 뒤로 새 기록이 없다. 두 값을 한 화면에 보여 주려면 서버마다 마지막으로 측정한 시각을 따로 찾아야 한다. 아직 측정값이 없는 C도 목록에는 남아야 한다.

![가상의 서버 A와 B에서 마지막으로 받은 CPU 사용률은 각각 42%와 18%다. 기록이 없는 C는 측정 전으로 표시한다.](/images/posts/mariadb-latest-per-group/server-samples.svg "서버마다 마지막으로 값이 들어온 시각은 다를 수 있다.")

CPU 사용률과 메모리 사용률을 따로 수집한다면, 같은 서버에도 지표가 여러 개 등록된다. 서버와 지표의 조합을 `metric_stream`에 하나씩 등록하고, 측정할 때마다 `metric_point`에 시각과 값을 한 건씩 쌓는 구조를 생각해 보자. CPU 현황을 볼 때는 CPU 지표만 골라 각각의 마지막 측정값을 가져온다.

```sql
SELECT s.host_name, p.sampled_at, p.value AS cpu_percent
FROM metric_stream AS s
LEFT JOIN metric_point AS p
  ON p.stream_id = s.id
 AND p.sampled_at = (
     SELECT MAX(h.sampled_at)
     FROM metric_point AS h
     WHERE h.stream_id = s.id
 )
WHERE s.metric_name = 'cpu.percent'
ORDER BY s.host_name;
```

*측정 이력 예시 · A의 CPU 지표(`stream_id = 17`)에서 두 건 발췌*

| stream_id | sampled_at | value (%) |
| ---: | --- | ---: |
| 17 | 10:01 | 36 |
| 17 | 10:03 | 42 |

괄호 안의 `MAX(h.sampled_at)`부터 보면 흐름이 보인다. 지금 읽고 있는 `s.id`가 A의 CPU 지표라면 이 식의 답은 10시 3분이다. 바깥 조회는 같은 지표의 10시 3분 기록에서 42%를 가져온다. C처럼 측정 기록이 없으면 `LEFT JOIN` 덕분에 서버 이름은 남고 측정값만 빈다.

여기서 최신 시각을 구하는 조회는 바깥 행의 `s.id`를 받아 쓴다. 이런 조회를 **상관 서브쿼리**라고 한다. 측정 이력에는 `(stream_id, sampled_at)` 순서의 고유 인덱스가 있어 지표 하나의 기록은 시간순으로 모여 있다.

## 인덱스를 쓰면서 어디까지 읽었을까

로컬 실험에서는 서버 다섯 대가 30일 동안 1분마다 측정값을 하나씩 보낸 상황을 재현했다. 서버 한 대에 43,200건, 모두 합하면 216,000건이다. 먼저 `EXPLAIN`으로 계획을 보니 최신 시각을 구하는 서브쿼리는 복합 인덱스의 첫 열로 해당 서버의 기록을 찾고 있었다. 그런데 예상 조회량은 한 번에 18,696행이었다.

*변경 전 로컬 실험의 EXPLAIN · 테이블 별칭은 본문 예시에 맞춰 표기*

| select_type | table | type | key | rows (예상) |
| --- | --- | --- | --- | ---: |
| PRIMARY | s | index | PRIMARY | 5 |
| PRIMARY | p | eq_ref | PRIMARY | 1 |
| DEPENDENT SUBQUERY | h | ref | PRIMARY | **18,696** |

실제로도 그렇게 많이 읽었을까? MariaDB에서 `SELECT` 앞에 `ANALYZE FORMAT=JSON`을 붙이면 쿼리를 실행한 뒤 예상치와 실측치를 나란히 볼 수 있다. 최신값을 찾는 부분에서 세 항목을 추렸다.

```json
{
  "rows": 18696,
  "r_rows": 43200,
  "r_loops": 15
}
```

`rows`가 실행 전 예상치라면 `r_rows`는 **한 번에 실제로 읽은 평균 행 수**다. 43,200행이면 서버 한 대에 쌓인 이력 전부다. 이 부분을 실행한 횟수(`r_loops`)가 15회였으니, SQL 한 번에 최신값을 찾느라 누적 648,000행을 읽었다. 전체 실행시간 약 556ms 중 약 555ms가 이 서브쿼리에서 흘렀다.

인덱스 덕분에 다른 서버의 기록까지 뒤질 필요는 없었다. 그렇다면 **이 서버의 기록 중 맨 끝에 있는 시각만 읽을 수는 없었을까?**

## 서버 하나를 지정하자 같은 MAX()가 다르게 실행됐다

차이를 확인하려고 최신 시각을 구하는 서브쿼리만 떼어 냈다. `MAX()`와 인덱스는 그대로 두고, 바깥에서 받던 지표 ID만 숫자로 고정했다. A의 CPU 지표가 17번이라면 다음과 같다.

```sql
EXPLAIN
SELECT MAX(sampled_at)
FROM metric_point
WHERE stream_id = 17;
```

*단일 지표로 고정한 로컬 실험 · ANALYZE FORMAT=JSON 발췌*

```json
{
  "query_optimization": { "r_total_time_ms": 0.286664406 },
  "query_block": {
    "select_id": 1,
    "table": { "message": "Select tables optimized away" }
  }
}
```

로컬 실험에서 서버를 하나로 고정하자 실행계획에 `Select tables optimized away`가 나왔다. 여기서는 MariaDB가 최적화 단계에서 이미 최댓값을 구해, 실행 단계에서 이력을 읽으며 집계할 필요가 없어졌다는 뜻이다.

[MariaDB 공식 문서](https://mariadb.com/docs/server/ha-and-performance/optimization-and-tuning/query-optimizer/minmax-optimization#minmax-optimization-without-group-by)는 `GROUP BY` 없이 한 테이블에서 최댓값을 구할 때, 인덱스를 한 번만 찾아도 되는 조건 중 하나를 이렇게 설명한다.

> “… with a constant for all prefix parts of the key before the argument to MIN()/MAX().”

여기서 *prefix parts*는 복합 인덱스에서 **최댓값을 구할 열보다 앞에 놓인 열들**이다. 문서에 나온 예를 보면 뜻이 분명해진다. 인덱스가 `(a, b, c)` 순서라면 `MAX(c)`를 구할 때 `WHERE a=const AND b=const`로 앞의 두 열을 모두 고정한다. 그래야 인덱스에서 살펴볼 구간이 하나로 좁혀지고, 그 구간의 맨 끝에 있는 `c`가 곧 답이다.

인덱스 `(stream_id, sampled_at)`에서 수집 시각 앞에 놓인 열은 `stream_id` 하나다. `WHERE stream_id = 17`이면 어느 구간의 끝을 찾아갈지 미리 정해진다. 그곳에 있는 시각이 10시 3분이라면 MariaDB는 `MAX(sampled_at)`을 그 시각으로 대체한다.

원래 조건인 `WHERE h.stream_id = s.id`에서는 지표 ID를 **바깥 행을 읽을 때** 받는다. A의 CPU 지표를 읽는 동안에는 ID가 17로 고정돼 있지만, B로 넘어가면 다른 지표의 최신 시각이 필요하다. A에서 구한 10시 3분을 쿼리 전체의 답으로 쓸 수 없는 이유다. 이번 실행계획에서 MariaDB는 실행 중에 각 지표의 인덱스 구간을 찾고, 그 안의 기록을 모두 읽어 최댓값을 계산했다.

## 최신순으로 한 건만 읽으면 어떨까

지표 ID는 그대로 바깥 조회에서 받되, 최신 시각을 찾는 방법을 바꿔 봤다. `MAX()`로 수집 시각을 집계하던 자리에 다음 서브쿼리를 넣었다.

```sql
SELECT h.sampled_at
FROM metric_point AS h
WHERE h.stream_id = s.id
ORDER BY h.sampled_at DESC
LIMIT 1
```

![A 서버의 10시부터 10시 3분까지 기록을 읽은 경로와, 10시 3분 한 건만 읽고 멈춘 경로](/images/posts/mariadb-latest-per-group/index-walk.svg "A 서버의 같은 인덱스 구간을 서로 다르게 읽은 두 실행계획")

A의 구간을 최신순으로 읽으면 첫 행이 바로 10시 3분 기록이다. 인덱스가 이미 수집 시각순이어서 따로 정렬할 필요도 없다. `LIMIT 1` 덕분에 이 한 건에서 조회가 끝난다. C처럼 기록이 없는 서버의 최신 시각은 이전과 똑같이 `NULL`이다.

## 예상 행 수는 그대로였지만 실제로는 한 행만 읽었다

로컬 데이터에서 두 쿼리가 같은 다섯 행을 반환하는지 먼저 확인했다. 이어서 워밍업 후 두 쿼리를 번갈아 다섯 번씩 실행했다. 아래는 각각 전체 SQL 실행시간이 중앙값이었던 회차의 실행 통계다.

| 실행 통계 | `MAX()` | 최신순 한 건 |
| --- | ---: | ---: |
| 조회당 예상 행 수 | 18,696 | 18,696 |
| 조회당 실제 읽은 행 수 | 43,200 | **1** |
| 최신값 조회 횟수 | 15 | 15 |
| 누적 조회량 (행) | 648,000 | **15** |
| 버퍼 풀 페이지 접근 횟수 | 3,624 | 90 |
| 서브쿼리 누적 실행시간 | 555.56ms | 0.24ms |
| 전체 SQL 실행시간 | 556.16ms | **0.40ms** |

예상 행 수만 비교했다면 달라진 게 없어 보인다. 최신값을 찾으러 간 횟수도 15회로 같았다. 차이는 한 번 찾을 때 생겼다. 매번 서버 한 대의 이력을 전부 읽던 조회가 첫 행에서 끝나면서 누적 조회량이 648,000행에서 15행으로 줄었다.

다른 조회와 응답 구성까지 포함한 로컬 API에서도 차이가 났다. 요청을 하나 보냈을 때 응답시간은 약 903ms에서 26ms로, 다섯 개를 동시에 보냈을 때는 약 2.72초에서 57ms로 줄었다. 앞 표의 0.40ms는 이 가운데 최신값을 조회하는 SQL 자체에 걸린 시간이다.

| 로컬 API 요청 조건 | 변경 전 응답시간 | 변경 후 응답시간 |
| --- | ---: | ---: |
| 단일 요청 | 902.7ms | 25.6ms |
| 동시 요청 5개 | 2,715.6ms | 57.0ms |

## 정리

지표 하나를 지정했을 때는 `MAX()`가 인덱스 끝에서 최신 시각을 바로 찾았다. 그런데 같은 식을 서버 목록 안에서 실행하자, 지표 하나의 최신 시각을 구하려고 이력 43,200행을 읽었다. 이미 인덱스에 필요한 순서로 기록이 모여 있었으니 새 인덱스를 만들 이유는 없었다. 목록 쿼리만 최신순으로 한 건 읽도록 바꾸자 실제 조회량도 지표당 한 행으로 줄었다.

이번에 얻은 기준은 하나다. **최신 한 건을 찾는 비용은 그 조회가 쓰이는 형태 그대로 측정한다.** 서버 하나로 떼어 낸 쿼리만 봤다면 나도 병목을 지나쳤을 것이다. 다음에 목록 조회가 느리면 목록 SQL에 `ANALYZE FORMAT=JSON`을 붙여, 최신값을 찾는 부분이 한 번에 몇 행을 읽고(`r_rows`) 몇 번 반복되는지(`r_loops`)부터 확인할 생각이다.

## 참고 자료

- [MariaDB — MIN/MAX optimization](https://mariadb.com/docs/server/ha-and-performance/optimization-and-tuning/query-optimizer/minmax-optimization)
- [MariaDB — ANALYZE FORMAT=JSON](https://mariadb.com/docs/server/reference/sql-statements/administrative-sql-statements/analyze-and-explain-statements/analyze-format-json)
