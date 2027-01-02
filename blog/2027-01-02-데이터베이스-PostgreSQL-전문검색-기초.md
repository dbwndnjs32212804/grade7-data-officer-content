# 데이터직 데이터베이스 공부: PostgreSQL 전문 검색, 단어 검색과 검색 결과 정렬 이해하기

기관의 공지사항이나 사업 안내문이 수천 건 쌓였다고 가정해 보겠습니다. 사용자가 “public data”를 검색하면 제목이나 본문에서 관련 문서를 찾아야 합니다. 이때 단순히 글자 일부가 포함되어 있는지만 검사하는 방법과, 문서를 단어 단위로 분석해 검색하는 방법은 결과가 다를 수 있습니다.

이번 글에서는 PostgreSQL의 전문 검색(full text search)을 가상의 문서 자료로 살펴봅니다. `tsvector`와 `tsquery`, 검색 연산자 `@@`, 검색어 처리 방식, GIN 인덱스와 검색 순위까지 연결합니다. 예시는 실제 기관의 데이터가 아니며 특정 시험의 출제 범위를 보장하지 않습니다.

## 1. 전문 검색은 무엇을 다르게 볼까?

`LIKE '%data%'`는 지정한 문자 패턴이 문자열 안에 나타나는지를 확인합니다. 반면 PostgreSQL 전문 검색은 설정에 따라 문서를 토큰으로 나누고 사전을 이용해 검색에 쓰는 정규화된 단어인 렉심(lexeme)으로 만듭니다. 검색어도 같은 방식으로 처리한 뒤 문서의 렉심과 비교합니다.

예를 들어 영어 설정에서는 `rats`가 `rat`으로 정규화될 수 있고, 검색에 유용하지 않다고 정의된 일부 단어는 불용어로 제거될 수 있습니다. 따라서 전문 검색은 원문에 입력한 글자 그대로가 있는지 확인하는 작업과 같지 않습니다. 검색어와 문서에서 서로 다른 설정을 사용하면 예상과 다른 결과가 나올 수 있습니다.

| 구분 | 문자열 패턴 검색 | PostgreSQL 전문 검색 |
| --- | --- | --- |
| 판단의 중심 | 지정한 문자 패턴 | 설정에 따라 분석된 렉심과 검색 조건 |
| 예시 | `LIKE '%data%'` | `to_tsvector(...) @@ plainto_tsquery(...)` |
| 유의점 | 대소문자·패턴과 DB 설정을 확인 | 사전·불용어·설정과 검색어 함수를 확인 |

어느 쪽이 항상 더 좋다고 단정할 수는 없습니다. 제품 코드처럼 정확한 문자열 일부를 찾는 문제와 문서의 주제를 검색하는 문제는 요구사항부터 다릅니다. 실제 서비스에서는 검색 목적과 언어, 자료량, 기대 결과를 함께 검토해야 합니다.

## 2. 먼저 데이터의 모양을 정하기

아래 표는 학습을 위한 가상의 문서입니다. 영어 설정의 동작을 이해하기 위해 예시 문서를 영어로 작성했습니다. PostgreSQL 문법 예제이며, 운영 데이터베이스가 아니라 별도의 실습 환경에서 실행한다고 가정합니다.

| id | title | body |
| --- | --- | --- |
| 1 | Public data guide | Public data supports local planning. |
| 2 | Data quality checklist | Check data quality before publication. |
| 3 | Planning notice | A planning meeting will be held. |
| 4 | Data archive | NULL |

```sql
CREATE TEMP TABLE practice_documents (
    id integer PRIMARY KEY,
        title text,
            body text
            );

            INSERT INTO practice_documents (id, title, body) VALUES
              (1, 'Public data guide', 'Public data supports local planning.'),
                (2, 'Data quality checklist', 'Check data quality before publication.'),
                  (3, 'Planning notice', 'A planning meeting will be held.'),
                    (4, 'Data archive', NULL);
                    ```

                    실습을 끝낸 뒤 영구 테이블을 지우는 명령을 실행할 필요가 없도록 임시 테이블을 사용했습니다. 실제 업무에서는 데이터 접근 권한과 테스트 환경을 먼저 확인해야 합니다.

                    ## 3. `tsvector`: 문서를 검색 가능한 형태로

                    `to_tsvector`는 문서를 분석해 `tsvector`를 만듭니다. 공식 문서에 따르면 이 값에는 정규화된 렉심과 문서 내 위치 정보가 들어갑니다.

                    ```sql
                    SELECT to_tsvector('english', 'The fat rats');
                    ```

                    영어 설정에서는 `The`가 불용어로 제거되고 `rats`는 `rat`으로 정규화됩니다. 결과에 표시되는 위치는 원래 문서에서의 위치와 관련이 있으므로 단순히 렉심 목록만 있는 것이 아닙니다. 실제 처리 결과는 선택한 설정과 사전에 따라 달라집니다.

                    우리 예제에서는 제목과 본문을 합쳐 검색 대상으로 만들 수 있습니다.

                    ```sql
                    SELECT id,
                           to_tsvector(
                                      'english',
                                                 coalesce(title, '') || ' ' || coalesce(body, '')
                                                        ) AS document_vector
                                                        FROM practice_documents
                                                        ORDER BY id;
                                                        ```

                                                        여기서 `coalesce`는 NULL을 빈 문자열로 바꿉니다. 예를 들어 4번 문서의 본문은 NULL이지만 제목은 검색 대상에 포함됩니다. `title || ' ' || body`만 사용하면 한쪽이 NULL일 때 전체 결합 결과가 NULL이 될 수 있습니다. 중간의 공백은 제목 끝 단어와 본문 첫 단어가 붙는 것을 방지합니다.

                                                        ## 4. `tsquery`와 `@@`: 무엇을 찾을 것인가?

                                                        검색 조건도 전문 검색에 맞는 `tsquery` 형태가 필요합니다. 그리고 `@@`는 문서 벡터가 검색 조건과 맞는지 검사합니다.

                                                        ```sql
                                                        SELECT id, title
                                                        FROM practice_documents
                                                        WHERE to_tsvector(
                                                                  'english', coalesce(title, '') || ' ' || coalesce(body, '')
                                                                        ) @@ plainto_tsquery('english', 'public data')
                                                                        ORDER BY id;
                                                                        ```

                                                                        `plainto_tsquery`는 일반적인 텍스트를 분석하고 남은 단어 사이에 AND 조건을 만듭니다. 위 자료에서 예상되는 결과는 1번 문서입니다. 2번과 4번에는 `data`가 있지만 `public`은 없기 때문입니다. 실행 결과를 볼 때는 실제 설정, 입력 데이터, 버전과 사전을 함께 확인하세요.

                                                                        논리 조건을 직접 표현하는 `to_tsquery`도 있습니다.

                                                                        ```sql
                                                                        SELECT id, title
                                                                        FROM practice_documents
                                                                        WHERE to_tsvector(
                                                                                  'english', coalesce(title, '') || ' ' || coalesce(body, '')
                                                                                        ) @@ to_tsquery('english', 'public | quality')
                                                                                        ORDER BY id;
                                                                                        ```

                                                                                        `|`는 OR입니다. 가상 자료에서는 1번과 2번이 해당합니다. `&`는 AND, `!`는 NOT을 나타냅니다. 다만 `to_tsquery`는 입력 자체가 검색식 문법에 맞아야 합니다. 일반 사용자가 입력한 문장을 그대로 이 함수에 넣는다면 문법 오류가 날 수 있습니다.

                                                                                        ## 5. 검색어 함수의 차이

                                                                                        | 함수 | 입력 해석 | 적합한 학습 상황 |
                                                                                        | --- | --- | --- |
                                                                                        | `to_tsquery` | `&`, `|`, `!` 등 검색식 연산자를 사용 | 검색 조건을 개발자가 명시적으로 구성 |
                                                                                        | `plainto_tsquery` | 일반 텍스트의 남은 단어를 AND로 연결 | 모든 핵심 단어가 들어간 문서 찾기 |
                                                                                        | `phraseto_tsquery` | 단어의 순서와 거리를 고려하는 구문 조건 생성 | 특정 표현의 단어 순서 찾기 |
                                                                                        | `websearch_to_tsquery` | 일반 검색어, 따옴표, OR, `-` 등을 검색식으로 해석 | 검색창과 비슷한 입력 처리 |

                                                                                        예를 들어 `websearch_to_tsquery('english', 'data -quality')`는 `data`는 포함하고 `quality`는 제외하는 조건으로 해석됩니다. 공식 문서는 이 함수가 입력 문법 오류를 발생시키지 않도록 설계되었다고 설명합니다. 그렇다고 결과가 항상 사용자의 의도와 같다는 뜻은 아닙니다. 불용어만 입력한 경우 등도 별도로 시험해야 합니다.

                                                                                        `phraseto_tsquery`는 단순한 원문 문자열 일치가 아니라 분석된 렉심의 순서와 거리를 기준으로 합니다. 구두점, 불용어, 정규화 처리 때문에 사용자가 기대하는 정확한 원문 일치와는 차이가 날 수 있습니다.

                                                                                        ## 6. 검색 결과에 순서를 붙이기

                                                                                        조건에 맞는 문서가 많다면 어떤 문서를 먼저 보여 줄지도 결정해야 합니다. 다음 예는 가상의 제목과 본문을 벡터로 만들고, 검색어와의 관련도 점수로 정렬합니다.

                                                                                        ```sql
                                                                                        WITH query_term AS (
                                                                                            SELECT plainto_tsquery('english', 'data') AS q
                                                                                            ), indexed_documents AS (
                                                                                                SELECT id, title,
                                                                                                           to_tsvector('english',
                                                                                                                          coalesce(title, '') || ' ' || coalesce(body, '')) AS doc
                                                                                                                              FROM practice_documents
                                                                                                                              )
                                                                                                                              SELECT d.id, d.title, ts_rank(d.doc, q.q) AS score
                                                                                                                              FROM indexed_documents AS d
                                                                                                                              CROSS JOIN query_term AS q
                                                                                                                              WHERE d.doc @@ q.q
                                                                                                                              ORDER BY score DESC, d.id;
                                                                                                                              ```
                                                                                                                              
                                                                                                                              조건에 맞는 문서는 1번, 2번, 4번입니다. 점수는 검색어가 문서에 어떻게 나타나는지에 따라 계산되며, 점수가 같은 경우 `id`를 보조 정렬 기준으로 사용했습니다. 점수의 구체적인 값이나 순서는 위 SQL의 실행 결과를 확인해야 합니다.
                                                                                                                              
                                                                                                                              공식 문서의 `ts_rank`는 일치하는 렉심의 빈도를 고려합니다. `ts_rank_cd`는 일치한 렉심 사이의 근접성도 고려합니다. 이 점수는 정답 확률이나 객관적인 백분율이 아닙니다. 최신성이나 문서 유형이 중요하다면 서비스 목적에 맞는 별도 기준을 검토해야 합니다. 불필요하게 개인정보가 들어간 문서를 검색 대상으로 포함하지 않는 데이터 관리도 중요합니다.
                                                                                                                              
                                                                                                                              ## 7. 문서가 많아지면: GIN 인덱스
                                                                                                                              
                                                                                                                              작은 실습 데이터에서는 인덱스 없이도 검색할 수 있습니다. 문서가 많아질 때 PostgreSQL 공식 문서는 전문 검색에 GIN 인덱스를 만드는 예를 소개합니다. 다음은 앞의 임시 테이블을 이용한 표현식 인덱스입니다.
                                                                                                                              
                                                                                                                              ```sql
                                                                                                                              CREATE INDEX practice_documents_search_idx
                                                                                                                              ON practice_documents
                                                                                                                              USING GIN (
                                                                                                                                  to_tsvector('english',
                                                                                                                                          coalesce(title, '') || ' ' || coalesce(body, ''))
                                                                                                                                          );
                                                                                                                                          ```
                                                                                                                                          
                                                                                                                                          검색 쿼리에서도 같은 설정과 같은 표현식을 사용해야 해당 표현식 인덱스가 이용될 수 있습니다.
                                                                                                                                          
                                                                                                                                          ```sql
                                                                                                                                          EXPLAIN
                                                                                                                                          SELECT id, title
                                                                                                                                          FROM practice_documents
                                                                                                                                          WHERE to_tsvector('english',
                                                                                                                                                    coalesce(title, '') || ' ' || coalesce(body, ''))
                                                                                                                                                          @@ plainto_tsquery('english', 'data');
                                                                                                                                                          ```
                                                                                                                                                          
                                                                                                                                                          인덱스를 만들었다고 언제나 그 인덱스를 선택하는 것은 아닙니다. 특히 네 행뿐인 실습 표에서는 전체 읽기가 더 적절하다고 판단될 수도 있습니다. `EXPLAIN`으로 계획을 확인하고 실제 데이터 규모와 분포를 고려해 평가하세요. 공식 문서는 다른 방법으로 검색용 `tsvector`를 저장하는 생성 열과 GIN 인덱스를 함께 사용하는 방법도 설명합니다. 인덱스는 검색을 돕지만 저장 공간과 데이터 변경 시 유지 비용도 고려해야 합니다.
                                                                                                                                                          
                                                                                                                                                          ## 8. 한국어 자료에 적용할 때 주의할 점
                                                                                                                                                          
                                                                                                                                                          위 예제의 `english` 설정은 영어의 예시일 뿐입니다. 한국어 검색에 그대로 적용해서 조사 분리나 활용형 처리까지 적절히 될 것이라고 가정하면 안 됩니다. PostgreSQL의 파서·사전·설정에 따라 어떤 토큰이 어떤 렉심으로 처리되는지 달라집니다.
                                                                                                                                                          
                                                                                                                                                          한국어 서비스라면 대표적인 문서와 검색어를 준비해 검색 결과를 직접 검증하고, 필요한 언어 분석 도구나 별도 검색 방식을 검토하세요. 외래어, 띄어쓰기, 약어, 오탈자, 기관별 용어, 개인정보 노출 여부도 함께 점검할 항목입니다. 전문 검색이 모든 언어에서 자동으로 같은 품질을 보장하는 것은 아닙니다.
                                                                                                                                                          
                                                                                                                                                          ## 9. 자주 하는 실수 체크리스트
                                                                                                                                                          
                                                                                                                                                          1. **전문 검색을 부분 문자열 검색과 같은 것으로 여긴다.** 렉심 분석과 `LIKE`는 판단 기준이 다릅니다.
                                                                                                                                                          2. **문서와 검색어의 설정을 다르게 사용한다.** 같은 언어 설정과 사전으로 처리했는지 확인합니다.
                                                                                                                                                          3. **NULL을 고려하지 않는다.** 제목이나 본문이 NULL일 때도 나머지 내용을 검색하려면 `coalesce`를 검토합니다.
                                                                                                                                                          4. **일반 입력을 무조건 `to_tsquery`에 넣는다.** 검색식 문법을 기대하는 함수인지 먼저 확인합니다.
                                                                                                                                                          5. **관련도 점수를 정답 확률로 해석한다.** 서비스별로 좋은 결과의 기준은 다르며 점수 자체는 확률이 아닙니다.
                                                                                                                                                          6. **인덱스가 항상 사용된다고 가정한다.** 실제 계획과 자료량을 확인하고, 표현식 및 설정을 일치시킵니다.
                                                                                                                                                          7. **영어 설정만 시험한 뒤 한국어에도 같다고 가정한다.** 실제 검색 언어의 예시와 기대 결과를 따로 검증합니다.
                                                                                                                                                          8. **정렬의 동점 기준을 빼먹는다.** 같은 점수인 결과의 순서를 안정적으로 보여 주려면 고유 식별자 등 보조 기준을 명시합니다.
                                                                                                                                                          
                                                                                                                                                          ## 10. 연습문제
                                                                                                                                                          
                                                                                                                                                          ### 문제 1. 검색 함수 구분
                                                                                                                                                          
                                                                                                                                                          사용자가 일반 텍스트로 `public data`를 입력했을 때 남은 단어가 모두 들어간 문서를 찾고 싶습니다. `to_tsquery`와 `plainto_tsquery` 중 어느 쪽을 먼저 검토할까요?
                                                                                                                                                          
                                                                                                                                                          **해설:** `plainto_tsquery`입니다. 일반 텍스트를 분석하고 남은 단어들을 AND로 연결합니다. `to_tsquery`는 검색식 연산자 등을 포함한 문법을 기대합니다.
                                                                                                                                                          
                                                                                                                                                          ### 문제 2. NULL과 결합
                                                                                                                                                          
                                                                                                                                                          4번 문서의 본문이 NULL입니다. 제목이라도 검색하려면 검색 벡터를 만들 때 어떤 처리가 필요할까요?
                                                                                                                                                          
                                                                                                                                                          **해설:** `coalesce(title, '')`와 `coalesce(body, '')`처럼 각 필드의 NULL을 빈 문자열로 대체하고, 단어가 붙지 않도록 중간에 공백을 넣습니다. 예제에서는 제목의 `Data`가 검색 대상이 됩니다.
                                                                                                                                                          
                                                                                                                                                          ### 문제 3. 검색 조건 해석
                                                                                                                                                          
                                                                                                                                                          `to_tsquery('english', 'public | quality')`의 `|`는 무엇을 뜻하고, 위 자료에서 어느 문서가 검색될까요?
                                                                                                                                                          
                                                                                                                                                          **해설:** OR 조건입니다. 가상 자료에서는 `public`이 있는 1번과 `quality`가 있는 2번이 검색됩니다. 설정과 사전은 위 예제를 그대로 사용합니다.
                                                                                                                                                          
                                                                                                                                                          ### 문제 4. 순위와 검색 결과
                                                                                                                                                          
                                                                                                                                                          `ts_rank`가 높은 문서가 업무상 반드시 가장 중요한 문서인가요?
                                                                                                                                                          
                                                                                                                                                          **해설:** 아닙니다. 함수의 점수는 검색 렉심에 관한 기준을 반영하지만 업무상 중요성 전체를 보장하지 않습니다. 최신성, 문서 종류, 담당 부서 등 별도 기준을 서비스 목적에 맞게 정하고 검증해야 합니다.
                                                                                                                                                          
                                                                                                                                                          ### 문제 5. 계획 확인
                                                                                                                                                          
                                                                                                                                                          GIN 인덱스를 만들었는데 작은 실습 표에 대한 `EXPLAIN`에서 전체 읽기가 나타났습니다. 인덱스 생성이 반드시 실패한 것일까요?
                                                                                                                                                          
                                                                                                                                                          **해설:** 아닙니다. 계획기는 작은 표의 전체 읽기를 선택할 수 있습니다. 인덱스가 실제로 생성됐는지와 검색 표현식·설정이 맞는지를 확인하고, 현실적인 데이터 양에서 계획을 검토합니다.
                                                                                                                                                          
                                                                                                                                                          ### 문제 6. 응용
                                                                                                                                                          
                                                                                                                                                          검색어 `data`가 포함되고 `quality`가 제외되는 검색을 검색창 스타일로 표현해 보세요.
                                                                                                                                                          
                                                                                                                                                          **해설:** `websearch_to_tsquery('english', 'data -quality')`를 사용할 수 있습니다. 이를 문서 벡터와 `@@`로 비교하면 됩니다. 이 역시 영어 설정에 따른 렉심 기준이라는 점을 잊지 마세요.
                                                                                                                                                          
                                                                                                    ## 11. 단계별 실습: 같은 단어라도 검색 방식에 따라 달라지는 결과
                                                                                                    
                                                                                                    이번에는 앞의 네 문서를 그대로 사용해 조건을 바꿔 보겠습니다. 실행 환경은 PostgreSQL이며 `practice_documents`가 같은 세션의 임시 테이블에 있다고 가정합니다.
                                                                                                    
                                                                                                    ### 단계 A: 분석한 결과부터 눈으로 확인하기
                                                                                                    
                                                                                                    ```sql
                                                                                                    SELECT id, title,
                                                                                                           to_tsvector('english', coalesce(title, '') || ' ' || coalesce(body, '')) AS doc
                                                                                                           FROM practice_documents
                                                                                                           ORDER BY id;
                                                                                                           ```
                                                                                                           
                                                                                                           첫 단계에서는 검색 결과를 먼저 짐작하기보다, 각 문서가 어떤 렉심으로 바뀌는지 확인합니다. 1번 문서에 `public`과 `data`가 각각 남아 있는지, 4번 문서에서 본문이 NULL이어도 제목에서 추출된 `data`가 남아 있는지 살펴보세요. 결과에 렉심과 위치가 함께 보인다면 원문 한 문장과 검색 표현이 동일하지 않다는 것을 확인할 수 있습니다.
                                                                                                           
                                                                                                           ### 단계 B: 한 단어와 두 단어의 조건 비교
                                                                                                           
                                                                                                           ```sql
                                                                                                           SELECT id, title
                                                                                                           FROM practice_documents
                                                                                                           WHERE to_tsvector('english', coalesce(title, '') || ' ' || coalesce(body, ''))
                                                                                                                 @@ plainto_tsquery('english', 'data')
                                                                                                                 ORDER BY id;
                                                                                                                 ```
                                                                                                                 
                                                                                                                 가상 자료 기준으로 1, 2, 4번이 선택됩니다. 검색어를 `public data`로 바꾸면 남은 두 렉심을 모두 포함해야 하므로 1번만 남습니다. 문서 4의 NULL 본문을 처리했기 때문에 제목에 있는 `data`가 검색된다는 점도 살펴보세요.
                                                                                                                 
                                                                                                                 ### 단계 C: 순서를 요구하는 검색 비교
                                                                                                                 
                                                                                                                 ```sql
                                                                                                                 SELECT id, title
                                                                                                                 FROM practice_documents
                                                                                                                 WHERE to_tsvector('english', coalesce(title, '') || ' ' || coalesce(body, ''))
                                                                                                                       @@ phraseto_tsquery('english', 'public data')
                                                                                                                       ORDER BY id;
                                                                                                                       ```
                                                                                                                       
                                                                                                                       1번은 제목과 본문에서 `public data`가 차례로 나타나므로 결과에 포함됩니다. 그러나 AND 조건은 두 단어의 순서가 같아야 한다고 요구하지 않습니다. 실습용으로 `SELECT plainto_tsquery('english', 'public data'), phraseto_tsquery('english', 'public data');`를 실행해 두 조건의 표현을 비교해 보세요. 문서 벡터가 NULL이거나 검색어가 불용어만으로 구성된 경우는 별도로 처리 방침을 정해야 합니다.
                                                                                                                       
                                                                                                                       ### 단계 D: 범위를 제한한 뒤 결과 읽기
                                                                                                                       
                                                                                                                       ```sql
                                                                                                                       SELECT id, title
                                                                                                                       FROM practice_documents
                                                                                                                       WHERE id <= 2
                                                                                                                         AND to_tsvector('english', coalesce(title, '') || ' ' || coalesce(body, ''))
                                                                                                                               @@ plainto_tsquery('english', 'data')
                                                                                                                               ORDER BY id;
                                                                                                                               ```
                                                                                                                               
                                                                                                                               전문 검색 조건과 일반 SQL 조건을 함께 쓸 수 있습니다. 여기서는 문서 번호가 2 이하인 행 중 `data`와 일치하는 1번과 2번만 반환합니다. 실제 업무에서는 게시 상태나 공개 범위를 따지는 조건이 필요할 수 있습니다. 검색 결과의 접근 권한은 별도로 설계하고 검사해야 하며, 검색 기능 자체가 권한 관리를 대신하지는 않습니다.
                                                                                                                               
                                                                                                                               ## 12. 검색 요구사항을 문장으로 바꿔 보기
                                                                                                                               
                                                                                                                               실무에서는 SQL을 쓰기 전에 무엇이 검색되어야 하는지 예시를 함께 정의하는 편이 좋습니다. 다음은 가상의 공공 문서 검색을 위한 질문입니다.
                                                                                                                               
                                                                                                                               | 확인할 요구사항 | 결정해야 할 내용 | 검증 예시 |
                                                                                                                               | --- | --- | --- |
                                                                                                                               | 검색 범위 | 제목만인지, 본문도 포함하는지 | 제목에만 단어가 있는 문서 |
                                                                                                                               | 단어 조합 | 모든 단어, 어느 한 단어, 제외 조건 중 무엇인지 | 두 단어 중 하나만 들어 있는 문서 |
                                                                                                                               | 문구 순서 | 순서가 바뀌면 다른 결과로 볼지 | `public data`와 `data public` |
                                                                                                                               | 빈 입력 | 빈 검색어와 불용어만 있는 입력을 어떻게 처리할지 | `the`만 입력한 경우 |
                                                                                                                               | 정렬 | 관련도 외에 어떤 보조 기준을 둘지 | 동점 문서의 고유 번호 |
                                                                                                                               | 접근 범위 | 공개 가능한 문서만 반환하는지 | 비공개 문서가 일치하는 경우 |
                                                                                                                               | 언어 | 어떤 사전과 형태 분석을 적용할지 | 한글 조사·영어 복수형이 섞인 문서 |
                                                                                                                               
                                                                                                                               이 표의 항목은 정답이 미리 하나로 정해진 것이 아닙니다. 검색창의 목적과 데이터 특성에 따라 정책을 먼저 정하고, 정책에 맞는 입력과 기대 결과를 테스트로 남겨야 합니다. 검색 결과가 없을 때 인기 문서를 대신 보여 줄지, 오탈자 교정을 제안할지도 별도의 서비스 결정입니다.
                                                                                                                               
                                                                                                                               ## 13. 제목과 본문의 중요도를 달리하는 예시
                                                                                                                               
                                                                                                                               가상의 문서 검색에서는 제목에 나타난 단어가 본문에만 나타난 단어보다 중요할 수 있습니다. PostgreSQL은 `setweight`로 각 렉심에 가중치 레이블을 붙이는 방식을 제공합니다.
                                                                                                                               
                                                                                                                               ```sql
                                                                                                                               WITH documents AS (
                                                                                                                                   SELECT id, title,
                                                                                                                                              setweight(to_tsvector('english', coalesce(title, '')), 'A') ||
                                                                                                                                                         setweight(to_tsvector('english', coalesce(body, '')), 'D') AS doc
                                                                                                                                                             FROM practice_documents
                                                                                                                                                             ), search AS (
                                                                                                                                                                 SELECT plainto_tsquery('english', 'data') AS q
                                                                                                                                                                 )
                                                                                                                                                                 SELECT d.id, d.title, ts_rank(d.doc, s.q) AS score
                                                                                                                                                                 FROM documents AS d
                                                                                                                                                                 CROSS JOIN search AS s
                                                                                                                                                                 WHERE d.doc @@ s.q
                                                                                                                                                                 ORDER BY score DESC, d.id;
                                                                                                                                                                 ```
                                                                                                                                                                 
                                                                                                                                                                 첫째, 제목 벡터에는 A, 본문 벡터에는 D 레이블을 붙입니다. 둘째, 벡터를 결합합니다. 셋째, 조건에 맞는 문서만 남긴 뒤 점수와 식별자로 정렬합니다. 기본 가중치는 공식 문서에 제시되어 있지만 업무상 적절한 비율인지는 별도 검증이 필요합니다. 제목의 단어가 많다는 이유만으로 모든 문서에서 기대한 순서가 나온다고 단정하지 말고, 대표 검색어별 기대 순위와 실제 결과를 비교하세요.
                                                                                                                                                                 
                                                                                                                                                                 앞에서 만든 표현식 인덱스는 단순 결합한 텍스트의 벡터를 대상으로 합니다. 이 가중 벡터 표현식과 동일한 인덱스라고 가정하면 안 됩니다. 성능이 필요하다면 실제 쿼리 표현식과 인덱스 설계를 함께 검토하고 실행 계획으로 확인해야 합니다.
                                                                                                                                                                 
                                                                                                                                                                 ## 14. 추가 연습문제와 풀이
                                                                                                                                                                 
                                                                                                                                                                 ### 문제 7. AND와 구문 검색
                                                                                                                                                                 
                                                                                                                                                                 가상의 두 문서가 각각 `public data`와 `data public`입니다. `plainto_tsquery('english', 'public data')`와 `phraseto_tsquery('english', 'public data')`는 어떻게 다르게 동작할까요?
                                                                                                                                                                 
                                                                                                                                                                 **풀이:** 불용어 제거와 정규화 후 두 렉심이 그대로 남는다고 가정하면 AND 조건은 순서와 무관하게 두 문서에 일치합니다. 구문 조건은 `public` 다음에 `data`가 오는 순서와 거리를 검사하므로 앞 문서만 일치합니다. 실제 텍스트가 더 복잡하면 문서 분석 결과와 위치를 함께 확인합니다.
                                                                                                                                                                 
                                                                                                                                                                 ### 문제 8. 쿼리의 검색 범위
                                                                                                                                                                 
                                                                                                                                                                 본문이 NULL인 4번 문서의 제목에는 `Data`가 있습니다. 제목만 검색하는 식과 본문만 검색하는 식의 결과는 어떻게 다를까요?
                                                                                                                                                                 
                                                                                                                                                                 **풀이:** 제목으로 만든 벡터는 `data` 검색에 일치합니다. 본문만 사용한다면 NULL을 빈 문자열로 바꾼 벡터에 해당 렉심이 없어 일치하지 않습니다. NULL을 그대로 `to_tsvector`에 넘기는 것과 빈 문서를 검색하는 것은 값 자체도 다르므로 구분해야 합니다.
                                                                                                                                                                 
                                                                                                                                                                 ### 문제 9. 결과 제한
                                                                                                                                                                 
                                                                                                                                                                 1, 2, 4번이 `data`와 일치할 때 `id < 4` 조건을 추가하면 어떤 행이 남나요?
                                                                                                                                                                 
                                                                                                                                                                 **풀이:** 1번과 2번입니다. 전문 검색 조건과 일반 조건을 AND로 결합했으므로 두 조건을 모두 만족해야 합니다. 결과 표시 순서를 보장하려면 필요한 `ORDER BY`도 별도로 씁니다.
                                                                                                                                                                 
                                                                                                                                                                 ### 문제 10. 표현식 인덱스 점검
                                                                                                                                                                 
                                                                                                                                                                 인덱스를 `to_tsvector('english', body)`로 만들었는데 검색에서는 `to_tsvector('english', coalesce(body, ''))`를 사용합니다. 두 식을 무조건 같은 인덱스로 처리한다고 볼 수 있을까요?
                                                                                                                                                                 
                                                                                                                                                                 **풀이:** 그렇게 가정하면 안 됩니다. NULL 처리까지 포함한 검색 표현식과 인덱스 표현식이 다릅니다. 업무상 필요한 NULL 정책을 먼저 정하고, 그에 맞춰 인덱스와 검색 조건을 설계한 뒤 실행 계획을 확인해야 합니다. `english`처럼 설정을 명시하는지도 함께 확인합니다.
                                                                                                                                                                 
                                                                                                                                                                 ### 문제 11. 검색 품질 테스트
                                                                                                                                                                 
                                                                                                                                                                 한국어 검색 결과가 예상과 다르다면 `english` 설정으로 바꾸는 것이 자동 해결책일까요?
                                                                                                                                                                 
                                                                                                                                                                 **풀이:** 아닙니다. 영어용 설정이 한국어 형태 분석을 보장하지 않습니다. 먼저 실패한 문서와 검색어, 기대 결과를 기록하고 실제 파싱 결과를 확인합니다. 그런 다음 해당 언어에 적합한 분석 도구나 검색 방식을 검토하고 동일한 테스트로 비교합니다.
                                                                                                                                                                 
                                                                                                                                                                 ### 문제 12. 동점 정렬
                                                                                                                                                                 
                                                                                                                                                                 점수가 같은 문서가 여럿일 때 `ORDER BY score DESC`만 쓰면 어떤 점을 주의해야 할까요?
                                                                                                                                                                 
                                                                                                                                                                 **풀이:** 같은 점수인 문서들 사이의 순서는 이 정렬 조건으로 정해지지 않습니다. 예제처럼 `ORDER BY score DESC, id`를 사용하면 고유한 `id`를 기준으로 동점 순서를 정할 수 있습니다. 결과 페이지를 나눠 보여 주는 경우에도 일관된 정렬 기준이 중요합니다.
                                                                                                                                                                 ## 마무리: 한 문장으로 정리하기
                                                                                                                                                          
                                                                                                                                                          PostgreSQL 전문 검색은 문서와 검색어를 설정에 맞게 분석한 뒤 렉심을 비교하는 기능입니다. `tsvector`는 문서의 검색 표현, `tsquery`는 검색 조건, `@@`는 일치 검사입니다. 목적에 맞는 검색어 함수와 언어 설정을 고르고, NULL과 인덱스 표현식, 결과 순서와 개인정보를 함께 점검해야 실무에 가까운 검색을 설계할 수 있습니다.
                                                                                                                                                          
                                                                                                                                                          ## 공식 출처
                                                                                                                                                          
                                                                                                                                                          - PostgreSQL 공식 문서, Tables and Indexes: 전문 검색 쿼리, GIN 및 표현식 인덱스, 생성 열 예제. https://www.postgresql.org/docs/current/textsearch-tables.html
                                                                                                                                                          - PostgreSQL 공식 문서, Controlling Text Search: 렉심 생성, 검색어 함수, 순위 함수와 NULL 처리. https://www.postgresql.org/docs/current/textsearch-controls.html
                                                                                                                                                          
                                                                                                                                                          #데이터직 #데이터베이스 #PostgreSQL #SQL #전문검색 #tsvector #tsquery #GIN인덱스 #공무원전공
                                                                                                                                                          
