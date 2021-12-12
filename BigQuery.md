1. Handling DateTime, Timestamp

<details>
Useful source to look at : [link](https://count.co/sql-resources/bigquery-standard-sql/string-functions-explained)

* Extract only certain format such as year, month, hour 
```
select extract (year from datetime(date)) as newdate, primary_type as crime_type, location_description as location, count(distinct unique_key) as totalcases
from `bigquery-public-data.chicago_crime.crime`
group by 1,2,3
order by 4 desc 
limit 200 
```
</details>