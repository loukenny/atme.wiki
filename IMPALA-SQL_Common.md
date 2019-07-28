# Logical Processing Order
  
![logical processing order](https://user-images.githubusercontent.com/53359899/62003067-c22e7980-b14b-11e9-8f52-c9dc8ddfba3d.PNG)
  
***
# Differentiating Techniques
서로 유사한 기능을 하는 다음 세 가지 경우
## Techniques
### Joins
* Combine _2+ tables_
  * simple operations/aggregations
  * ex) What is the total sales per employee?
  
### Correlated subqueries
* Match subqueries & tables or w subqueries
  * simplify syntax, allow you to circumvent multiple, complex joins
  * avoid limits of joins, _join two seperate columns in one table_
  * ***high processing time*** slow down
  * ex) Who does each employee report to in a company?
  
### Multiple/Nested subqueries
* Useful when _multi-step transformations_
  * improve accuracy & reproducibility
  * ex) What is the average deal size closed by each sales representative in the quarter?
  
### Common Table Expressions (CTEs)
* Organize subqueries sequentially
* Can reference other CTEs
  * useful when dealing w _large number of pieces_, _summary table_
  * ex) How did the marketing, sales, growth, engineering teams perform on key metrics?
  
## Which do I use?
* Depends on your database/question
  * use and reuse your queries
  * generate clear and accurate results
