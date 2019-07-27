## FUNCTIONS
### CASE WHEN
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
## Impala Date and Time Functions
* only `timestamp`
`now()`
`add_months(timestamp date, int months)`
`adddate(timestamp startdate, int days)`
`date_add(timestamp startdate, int days)`
`date_part(string, timestamp)`
`date_sub(timestamp startdate, int days)`
`datediff(timestamp enddate, timestamp startdate)`
`day(timestamp date)`
`dayname(timestamp date)`
`dayofweek(timestamp date)`
`dayofyear(timestamp date)`
`days_add(timestamp startdate, int days)`
`days_sub(timestamp startdate, int days)`
`extract(timestamp, string unit)`
~~~
  extract(year from now());
  extract(now(), "year");
~~~
`from_timestamp(datetime timestamp, pattern string)`
`from_unixtime(bigint unixtime[, string format])`
...
