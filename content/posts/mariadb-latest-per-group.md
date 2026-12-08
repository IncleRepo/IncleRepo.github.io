+++
title = '최신 한 건을 찾는데 MariaDB는 왜 4만 행을 읽었을까?'
slug = '18'
date = 2026-12-08T09:00:00+09:00
draft = false
description = '같은 복합 인덱스에서 MAX()와 ORDER BY … LIMIT 1이 서로 다르게 실행된 이유를 예상 행 수와 실제 조회량으로 살펴봅니다.'
categories = ['데이터베이스']
tags = ['MariaDB', '복합 인덱스', '실행 계획', '쿼리 최적화']
+++

최근 서버 모니터링 화면에 서버별 CPU 사용률을 표시하는 기능을 붙였다. 로컬에서 서버 다섯 대의 측정 이력을 넣고 조회해 봤더니, 다섯 줄을 가져오는 데만 0.5초가 넘게 걸렸다.

화면에 필요한 건 서버마다 가장 최근에 측정한 값 하나였다. 어디서 시간이 걸렸나 싶어 실행 통계를 열어 보니, 서버 한 대의 마지막 측정 시각을 찾으려고 평균 43,200행을 읽고 있었다.

## 화면에 필요한 건 서버마다 마지막 측정값 하나다

서버 A의 마지막 CPU 사용률은 10시 3분에 들어온 42%이고, B의 마지막 값은 10시 1분에 들어온 18%다. 두 값을 한 화면에 보여 주려면 서버마다 마지막으로 측정한 시각을 따로 찾아야 한다.

![서버 A의 최신 측정값은 10시 3분의 42%, B는 10시 1분의 18%다.](/images/posts/mariadb-latest-per-group/server-samples.svg "서버마다 마지막으로 값이 들어온 시각은 다를 수 있다.")

서버 한 대에서도 CPU 사용률과 메모리 사용률은 따로 측정한다. 아래 SQL에서 `metric_stream`은 서버별로 수집할 지표를 등록해 두는 테이블이고, `metric_point`에는 지표를 측정한 시각과 값이 쌓인다. CPU 현황을 볼 때는 등록된 지표 중 CPU 사용률만 골라 각각의 마지막 측정값을 가져온다.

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

A의 CPU 지표가 17번이라면, 이 쿼리는 아래 두 기록 중 어느 쪽을 가져올까?

| stream_id | sampled_at | value (%) |
| ---: | --- | ---: |
| 17 | 10:01 | 36 |
| 17 | 10:03 | 42 |

`MAX(h.sampled_at)`로 구하는 값은 마지막 수집 시각인 10시 3분이다. 바깥 조회는 지표 ID와 이 시각이 모두 일치하는 행을 찾아 `p.value`, 즉 CPU 사용률 42%를 가져온다.

최신 시각을 구하려면 먼저 어느 지표의 이력을 볼지 알아야 한다. 괄호 안의 조회가 바깥 행에서 지표 ID(`s.id`)를 받아 쓰는 이유다. 이런 조회를 **상관 서브쿼리**라고 한다.

## 인덱스를 쓰면서 어디까지 읽었을까

측정 이력의 고유 인덱스는 `(stream_id, sampled_at)`, 즉 지표 ID와 수집 시각 순서다. 앞의 표를 보면 두 기록 모두 17번이고, 10시 1분 기록 다음에 10시 3분 기록이 온다. 인덱스에서도 이렇게 같은 지표의 기록이 시간순으로 나란히 놓인다. 그래서 `stream_id = 17`을 찾을 때는 다른 지표의 기록을 하나씩 확인하지 않고 17번 기록이 있는 곳으로 바로 갈 수 있다.

그렇다면 17번 구간에 도착한 뒤에는 몇 행을 읽을까? 로컬에서 서버 다섯 대가 30일 동안 1분마다 측정값을 보낸 상황을 재현했다. 서버 한 대에 43,200건, 전체 216,000건이다. `EXPLAIN`을 보니 최신 시각을 찾는 서브쿼리(`h`)의 예상 조회량은 한 번에 18,696행이었다.

| select_type | table (예시 별칭) | type | key | ref | rows (예상) |
| --- | --- | --- | --- | --- | ---: |
| PRIMARY | s | index | PRIMARY | — | 5 |
| PRIMARY | p | eq_ref | PRIMARY | s.id, func | 1 |
| DEPENDENT SUBQUERY | h | ref | PRIMARY | **s.id** | **18,696** |

`h` 행에서 `type = ref`는 인덱스에서 같은 키 값을 가진 행을 찾는 방식이고, **`ref` 열의 `s.id`는 그때 쓴 검색값**이다. SQL의 `h.stream_id = s.id`와 짝지어 보면, 바깥 행의 ID가 17일 때 인덱스에서 17번 지표의 기록을 찾는다는 뜻이다.

그 기록을 실제로 몇 행이나 읽었을까? `SELECT` 앞에 `ANALYZE FORMAT=JSON`을 붙여 실행하니 `h`의 예상치와 실측치를 함께 볼 수 있었다.

```json
{
  "rows": 18696,
  "r_rows": 43200,
  "r_loops": 15
}
```

`rows`가 실행 전 예상치라면 `r_rows`는 **한 번에 실제로 읽은 평균 행 수**다. 43,200행이면 서버 한 대에 쌓인 이력 전부다. SQL 한 번에 이 조회를 15회 반복했으니(`r_loops`), 최신 시각을 찾는 데만 누적 648,000행을 읽었다. 전체 실행시간 556.16ms 중 이 서브쿼리에 걸린 시간은 555.56ms였다.

인덱스로 해당 지표를 찾은 뒤에도 최신 시각 하나를 구하려고 그 지표의 이력을 전부 읽은 셈이다. **이미 시간순으로 모여 있는 기록이라면 맨 끝의 시각만 가져올 수는 없을까?**

## 서버 하나를 지정하자 같은 MAX()가 다르게 실행됐다

이번에는 A의 CPU 지표만 따로 조회해 봤다. `MAX()`와 인덱스는 그대로 두고, 바깥 행에서 받아 오던 지표 ID 대신 17을 직접 넣었다.

```sql
ANALYZE FORMAT=JSON
SELECT MAX(sampled_at)
FROM metric_point
WHERE stream_id = 17;
```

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

여기서 *prefix parts*는 복합 인덱스에서 **최댓값을 구할 열보다 앞에 놓인 열들**을 말한다. 문서의 예처럼 인덱스가 `(a, b, c)` 순서라면, `MAX(c)`에서 말하는 앞쪽 열은 `a`와 `b`다. `WHERE a=const AND b=const`로 둘 다 고정하면 살펴볼 구간이 하나로 좁혀진다. 그 구간의 맨 끝에 있는 `c`가 최댓값이다.

이 원리를 A 서버에 적용해 보자. `WHERE stream_id = 17`이면 17번 기록 중 맨 끝에 있는 시각이 곧 최댓값이다. MariaDB는 최적화 단계에서 그 시각을 찾아 `MAX(sampled_at)` 자리에 넣는다.

서버 목록을 조회할 때는 `WHERE h.stream_id = s.id`의 `s.id`가 행마다 달라진다. A의 최신 시각은 10시 3분이지만, 다음 행에서 B를 만나면 B의 최신 시각인 10시 1분을 찾아야 한다. 그러니 `MAX(sampled_at)` 자리에 시각 하나를 미리 넣어 둘 수 없다. 이번 목록 조회에서 MariaDB는 지표 ID를 받을 때마다 그 지표의 기록을 모두 읽어 최신 시각을 구했다.

## 최신순으로 한 건만 읽으면 어떨까

서버 목록을 조회하려면 지표 ID는 여전히 바깥 행에서 받아야 한다. 대신 해당 지표의 기록을 최신순으로 읽으면, 첫 행에서 바로 같은 답을 얻을 수 있다. 그래서 `MAX()`로 집계하던 부분만 다음과 같이 바꿨다.

```sql
SELECT h.sampled_at
FROM metric_point AS h
WHERE h.stream_id = s.id
ORDER BY h.sampled_at DESC
LIMIT 1
```

![A 서버의 10시부터 10시 3분까지 기록을 읽은 경로와, 10시 3분 한 건만 읽고 멈춘 경로](/images/posts/mariadb-latest-per-group/index-walk.svg "A 서버의 같은 인덱스 구간을 서로 다르게 읽은 두 실행계획")

A의 구간을 최신순으로 읽으면 첫 행이 바로 10시 3분 기록이다. 인덱스가 이미 수집 시각순이어서 따로 정렬할 필요도 없다. `LIMIT 1` 덕분에 이 한 건에서 조회가 끝난다.

## 예상 행 수는 그대로였지만 실제로는 한 행만 읽었다

먼저 두 쿼리로 같은 데이터를 조회해 결과가 다섯 행 모두 일치하는지 확인했다. 워밍업을 마친 뒤에는 두 쿼리를 번갈아 다섯 번씩 실행했다. 표에는 각 쿼리의 실행시간이 다섯 번 중 세 번째로 짧았을 때의 통계를 담았다.

| 실행 통계 | `MAX()` | 최신순 한 건 |
| --- | ---: | ---: |
| 조회당 예상 행 수 | 18,696 | 18,696 |
| 조회당 실제 읽은 행 수 | 43,200 | **1** |
| 최신값 조회 횟수 | 15 | 15 |
| 누적 조회량 (행) | 648,000 | **15** |
| 버퍼 풀 페이지 접근 횟수 | 3,624 | 90 |
| 서브쿼리 누적 실행시간 | 555.56ms | 0.24ms |
| 전체 SQL 실행시간 | 556.16ms | **0.40ms** |

최신 시각을 찾으러 간 횟수는 전후 모두 15회였다. 달라진 건 한 번에 읽은 행 수다. 43,200행씩 15번 읽던 쿼리가 한 행씩 15번 읽으면서 누적 조회량이 648,000행에서 15행으로 줄었다.

화면을 불러오는 시간도 줄었을까? 같은 데이터로 로컬 API에 요청을 보내 응답시간을 쟀다. 여기에는 최신값을 가져오는 SQL뿐 아니라 시간대별 CPU 평균을 조회하고 응답을 만드는 시간까지 포함된다.

| 로컬 API 요청 조건 | 변경 전 응답시간 | 변경 후 응답시간 |
| --- | ---: | ---: |
| 단일 요청 | 902.7ms | 25.6ms |
| 동시 요청 5개 | 2,715.6ms | 57.0ms |

## 정리

이번 조회를 개선하면서 두 가지를 배웠다.

1. **MariaDB가 `MAX()`를 어떻게 최적화하는지 알게 됐다.** 이번 쿼리에서는 복합 인덱스의 첫 열인 지표 ID를 상수로 고정하자, MariaDB가 그 구간의 끝에서 최신 시각을 바로 찾았다. 같은 인덱스를 써도 지표 ID를 바깥 행에서 받는 상관 서브쿼리에는 이 최적화가 적용되지 않았다.
2. **`EXPLAIN`의 예상 조회량이 크면 `ANALYZE`로 실제 읽은 행 수를 확인해 볼 만하다.** 이번에도 예상은 18,696행이었지만 실제로는 한 번에 평균 43,200행을 읽었다. 다만 `ANALYZE`는 조회 쿼리를 실제로 실행한다. 오래 걸릴 쿼리라면 운영 DB에 바로 돌리기보다 테스트 환경에서 먼저 확인하는 편이 좋다.

## 참고 자료

- [MariaDB — MIN/MAX optimization](https://mariadb.com/docs/server/ha-and-performance/optimization-and-tuning/query-optimizer/minmax-optimization)
- [MariaDB — ANALYZE FORMAT=JSON](https://mariadb.com/docs/server/reference/sql-statements/administrative-sql-statements/analyze-and-explain-statements/analyze-format-json)
