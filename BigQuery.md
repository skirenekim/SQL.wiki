1. Creating Tables to your project
<details>
You need to first create project and create new dataset underneath the project folder (`practice-publicdata.newdata`).
You can then save (temporary) tables from different dataset to your project folder. 

```
CREATE TABLE `practice-publicdata.newdata.new` AS
SELECT EXTRACT (year FROM datetime(date)) AS newdate, primary_type AS crime_type, location_description AS location, COUNT(DISTINCT unique_key) AS totalcases
FROM `bigquery-public-data.chicago_crime.crime`
GROUP BY 1,2,3
ORDER BY 4 DESC
LIMIT 200
```

```
CREATE OR REPLACE TABLE insights.top_crimes AS
SELECT primary_type AS crime_type, COUNT(DISTINCT unique_key) AS totalcases
FROM `bigquery-public-data.chicago_crime.crime`
GROUP BY 1
ORDER BY 1 DESC
LIMIT 100
```

</details>


2. Handling DateTime, Timestamp

<details>
Useful source to look at : https://count.co/sql-resources/bigquery-standard-sql/string-functions-explained

* Extract only certain format such as year, month, hour 
```
SELECT EXTRACT (year FROM DATETIME(date)) AS newdate, primary_type AS crime_type, location_description AS location, COUNT(DISTINCT unique_key) AS totalcases
FROM `bigquery-public-data.chicago_crime.crime`
GROUP BY 1,2,3
ORDER BY 4 DEST
LIMIT 200 
```
</details>