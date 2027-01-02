# 데이터베이스 GROUPING SETS: 소계의 NULL과 실제 NULL 구분하기
지역별 민원 집계표에 지역별 합계와 전체 합계를 함께 넣고 싶다면 어떻게 할까요? GROUPING SETS를 사용하면 하나의 질의에서 여러 묶음 기준을 지정할 수 있습니다. 다만 결과의 NULL이 원본의 미상 값인지, 소계를 나타내기 위해 비워진 값인지 구별해야 합니다.

이 글의 데이터는 모두 학습용 가상 사례입니다. 예시는 PostgreSQL 문법을 따릅니다.

## 1. 가상의 원본

지역별 건수 값이 서울 10, 부산 5, 지역 미상(NULL) 2라고 가정합니다. 전체 합계는 17이며, 지역 미상도 별도 묶음으로 집계해야 합니다.

## 2. 지역별 합계와 전체 합계를 함께 계산하기

```sql
WITH requests(region, amount) AS (
  VALUES ('서울'::text, 10), ('부산', 5), (NULL, 2)
  )
  SELECT region, GROUPING(region) AS is_total, SUM(amount) AS total_amount
  FROM requests
  GROUP BY GROUPING SETS ((region), ());
  ```

  `(region)`은 지역별 묶음이고 빈 묶음 `()`은 전체 행을 하나로 집계합니다. 정렬 조건을 쓰지 않았으므로 표시 순서는 보장되지 않습니다.

  결과는 서울·0·10, 부산·0·5, NULL·0·2, NULL·1·17입니다. 각 값의 순서는 region, is_total, total_amount입니다.

  ## 3. 왜 GROUPING을 확인할까요?

  전체 합계 행에서는 그룹화 기준에서 빠진 region이 NULL로 표시됩니다. 그러나 원본에도 NULL이 있으므로 region IS NULL만으로 전체 합계와 지역 미상을 나눌 수 없습니다.

  GROUPING(region)은 이 예시에서 해당 열이 현재 그룹화 집합에 포함되면 0, 빠지면 1을 반환합니다. 따라서 NULL·0·2는 지역 미상이고 NULL·1·17은 전체입니다.

  보고서에 표시할 때는 CASE에서 GROUPING(region) = 1이면 '전체', 그렇지 않고 region IS NULL이면 '지역 미상', 나머지는 region으로 정합니다. COALESCE(region, '전체')만 쓰면 원본 지역 미상까지 전체로 잘못 표시합니다.

  ## 4. 시험과 실무 체크리스트

  - 그룹화 집합마다 어떤 열이 묶음 기준인지 적어 봅니다.
  - 빈 괄호 ()가 전체 집계라는 점을 확인합니다.
  - 원본 NULL과 소계 때문에 생긴 NULL을 구분합니다.
  - 여러 열의 GROUPING은 비트 마스크를 반환하므로 열 순서와 비트 의미를 공식 문서에서 확인합니다.
  - 다른 DBMS에서는 지원 여부와 문법을 별도로 확인합니다.

  ## 공식 출처

  - PostgreSQL 공식 문서, GROUPING SETS: https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-GROUPING-SETS
  - PostgreSQL 공식 문서, GROUPING 연산: https://www.postgresql.org/docs/current/functions-aggregate.html#FUNCTIONS-GROUPING-TABLE
