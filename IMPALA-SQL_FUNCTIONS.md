# IMPALA SQL 문법
  
## FUNCTIONS
### (fx) CASE WHEN
* Categorizing data; SELECT Clause
  
<img src="https://user-images.githubusercontent.com/53359899/61989725-b3be6000-b06e-11e9-96bb-a6878bec6c3c.PNG" width="500"><br>
WHERE 절 설정  
<img src="https://user-images.githubusercontent.com/53359899/61989727-b751e700-b06e-11e9-9a48-27d7321ad094.PNG" width="500"><br> 
WHERE 절 8455를 HOME/AWAY로 설정X → ELSE 절 오류 발생  
이같은 문제를 방지하기 위해 WHERE 절에 specific condition 설정이 필요함 
<img src="https://user-images.githubusercontent.com/53359899/61989939-309f0900-b072-11e9-9ebf-0f314e54b00c.PNG" width="500"><br>
ELSE를 설정하던 안하던, 조건 외 나머지 결과 값은 항상 NULL  
해결하기 위해 WHERE절에서 filter로 CASE 사용해야 함
~~~
SELECT date,
        -- 홈팀, 원정팀 설정
        CASE WHEN hometeam_id = 8634 THEN 'FC Barcelona' 
         ELSE 'Real Madrid CF' END as home,
	CASE WHEN awayteam_id = 8634 THEN 'FC Barcelona' 
         ELSE 'Real Madrid CF' END as away,
        -- 경기 결과 경우의 수 설정
	CASE WHEN home_goal > away_goal AND hometeam_id = 8634 THEN 'Barcelona win!'
        WHEN home_goal > away_goal AND hometeam_id = 8633 THEN 'Real Madrid win!'
        WHEN home_goal < away_goal AND awayteam_id = 8634 THEN 'Barcelona win!'
        WHEN home_goal < away_goal AND awayteam_id = 8633 THEN 'Real Madrid win!'
        ELSE 'Tie!' END as outcome
FROM matches_spain
-- 홈팀, 원정팀 id 한정
WHERE (awayteam_id = 8634 OR hometeam_id = 8634)
      AND (awayteam_id = 8633 OR hometeam_id = 8633);
~~~
  
* Filtering data; WHERE Clause
필터로 사용하면서 결과값에서 보기 원하지 않는 데이터를 거를 수 있음
  
<img src="https://user-images.githubusercontent.com/53359899/61989957-7956c200-b072-11e9-967f-2b9b41ee69cd.PNG" width="500"><br> 
WHERE 절에서 CASE WHEN 구문에 END IS NOT NULL 명시 
  
* Aggregating data
  * CASE WHEN with COUNT
  * CASE WHEN with SUM
  * CASE WHEN with AVG
~~~
▷ COUNT
   SELECT season,
          COUNT(CASE WHEN hometeam_id = 8650
                      AND home_goal > away_goal
                     THEN id END) AS home_wins
          COUNT(CASE WHEN awayteam_id = 8650
                      AND away_goal > home_goal
                     THEN id END) AS away_wins
   FROM match
   GROUP BY season;

▷ SUM
   SELECT season,
          SUM(CASE WHEN hometeam_id = 8650
                   THEN home_goal END) AS home_goals
          SUM(CASE WHEN awayteam_id = 8650
                   THEN away_goal END) AS away_goals
   FROM match
   GROUP BY season;
→ ELSE 경우는 자동으로 NULL

▷ AVG
   SELECT season,
          ROUND(AVG(CASE WHEN hometeam_id = 8650
                         THEN home_goal END), 2) AS home_goals
          ROUND(AVG(CASE WHEN awayteam_id = 8650
                         THEN away_goal END), 2) AS away_goals
   FROM match
   GROUP BY season;

▷ Percentages w CASE & AVG ***
   SELECT season,
          ROUND(AVG(CASE WHEN hometeam_id = 8455 AND home_goal > away_goal THEN 1
                         WHEN hometeam_id = 8455 AND home_goal < away_goal THEN 0
                          END), 2) AS pct_homewins,
          ROUND(AVG(CASE WHEN awayteam_id = 8455 AND away_goal > home_goal THEN 1
                         WHEN awayteam_id = 8455 AND away_goal < home_goal THEN 0
                          END), 2) AS pct_awaywins
   FROM match
   GROUP BY season;
~~~
  
  
***  
## SUBQUERY
[SQL Style Guide](https://www.sqlstyle.guide/)
* nested query, useful for intermediary transformations
* subquery is processed before the main query
* mail/subquery 에 적절하게 필터가 사용되었는지 확인 필요
* 어느 위치에서나 사용 가능 - `SELECT`, `FROM`, `WHERE`, `GROUP BY`, `IN`
* 여러 개 사용 가능 - `SELECT`, `FROM`, `WHERE`
  * `SELECT 절`
     * need to return a _***single value***_
     * mathematical calculations
  * `FROM 절` 더 복잡한 결과 반환을 원할 때, 여러개 가능(alias, join)
     * restructure & transform
     * aggregates of aggregates
  * `WHERE 절` 오직 1개의 열만 반환할 수 있음
* return info - scalar quantities, list, table
  
### Correlated subquery
* 결과값을 내기 위해 외부 쿼리의 값을 사용
* re-run for every row generated in the final data set
* used for advanced joining, filtering and evaluating data  
①  
<img src="https://user-images.githubusercontent.com/53359899/61991026-8335f080-b085-11e9-997f-340b7273f18e.PNG" width="500"><br>
②  
<img src="https://user-images.githubusercontent.com/53359899/61991027-84ffb400-b085-11e9-863d-4e6550797177.PNG" width="500"><br>
① = ②, WHERE 절 서브쿼리만 차이
  
### Set Operator
 UNION | UNION ALL | INTERSECT | MINUS
 ----- | --------- | --------- | -----
   O   |     O     |     X     |   X
  
![KakaoTalk_20190725_021952689](https://user-images.githubusercontent.com/53359899/61989555-59240480-b06c-11e9-8a4c-b7e5955ec729.png)  
→ `LEFT JOIN`, `NOT EXISTS` as a `MINUS`

### Subquery as a Column
~~~
① = ②
①
   SELECT countries.name AS country, COUNT(*) AS cities_num
     FROM cities
          INNER JOIN countries
          ON countries.code = cities.country_code
   GROUP BY country
   ORDER BY cities_num DESC, country
   LIMIT 9;
② SELECT절에 서브쿼리를 바로 열로 사용할 수 있음
   SELECT countries.name AS country,
          (SELECT count(*)
             FROM cities
            WHERE countries.code = cities.country_code) AS cities_num
   FROM countries
   ORDER BY cities_num desc, country
   LIMIT 9;
~~~
  
***
##  JOIN
  
1. INNER JOIN
   1. INNER JOIN
   2. SELF JOIN
1. SELF JOIN
1. OUTER JOIN
   1. LEFT [OUTER] JOIN
   2. RIGHT [OUTER] JOIN
   3. FULL [OUTER] JOIN
1. CROSS JOIN
1. SEMI JOIN/ANTI JOIN
  
→ `SELF`, `SEMI`, `ANTI`) _built-in function 없기_ 때문에 적당히 활용해서 만들어야 함
