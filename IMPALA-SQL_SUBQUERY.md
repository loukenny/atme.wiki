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
* 메인쿼리의 값을 서브쿼리가 사용하고, 서브쿼리의 값을 받아서 메인쿼리가 계산하는 구조의 쿼리
* re-run for every row generated in the final data set
* used for advanced joining, filtering and evaluating data
      
| Simple                              | Correlated                                      |  
| ----------------------------------- | ----------------------------------------------- |  
| extracting, structuring, filtering  | can't be extracted on its own                   |  
| run _independently_from the main q  | _dependent_ on the main q to excute             |  
| evaluated once in the whole q       | evaluated in loops, ***signif slows down q runtime*** |
   
①  
<img src="https://user-images.githubusercontent.com/53359899/61991026-8335f080-b085-11e9-997f-340b7273f18e.PNG" width="500"><br>
②  
<img src="https://user-images.githubusercontent.com/53359899/61991027-84ffb400-b085-11e9-863d-4e6550797177.PNG" width="500"><br>
① = ②, WHERE 절 서브쿼리만 차이
  
### Nested subquery
* can be correlated or uncorrelated or combination of the a two
* can reference info from the outer subquery or main query
  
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