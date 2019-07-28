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
     * 하나의 열로서도 사용가능
  * `FROM 절` 더 복잡한 결과 반환을 원할 때, 여러개 가능(alias, join)
     * restructure & transform
     * aggregates of aggregates
  * `WHERE 절` 오직 1개의 열만 반환할 수 있음
* return info - scalar quantities, list, table
  
### Uncorrelated subquery
* s-q _does not contain_ a reference to the _outer query_
* s-q can run independently of the outer query
* commonly found w `WHERE`, `FROM`
* s-q executes only once and returns the results to the outer query
  
### Correlated subquery
* s-q _contains_ a reference to the _outer query_
* s-q cannot run independently of the outer query
* commonly found w `WHERE`, `SELECT`
* s-q executes only once and returns the results to the outer query
* 메인쿼리의 값을 서브쿼리가 사용하고, 서브쿼리의 값을 받아서 메인쿼리가 계산하는 구조의 쿼리, 쿼리 처리 시간이 걸리기 때문에 `INNER JOIN` 사용 고려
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
  
### Common Table Expressions (CTEs)
* excuted once, improves query performance
  * CTE is then stored in memory
* referencing other CTEs
* referencing itself `SELF JOIN`
<img src="https://user-images.githubusercontent.com/53359899/61991735-bb423100-b08f-11e9-8508-4ff4573c5216.PNG" width="500"><br>
① = ②   
①  
<img src="https://user-images.githubusercontent.com/53359899/61991768-1116d900-b090-11e9-9510-6a42dcacb8e3.PNG" width="500"><br>
② CTE 사용한 경우  
<img src="https://user-images.githubusercontent.com/53359899/61991769-12480600-b090-11e9-80dc-d743af8fdbf2.PNG" width="500"><br>
* 2개 이상 CTE 활용할 경우
<img src="https://user-images.githubusercontent.com/53359899/61991799-77036080-b090-11e9-9c58-99f17ec9a593.PNG" width="500"><br>