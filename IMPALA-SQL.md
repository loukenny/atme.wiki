# IMPALA SQL 문법
  
## SUBQUERY
= nested query
  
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
