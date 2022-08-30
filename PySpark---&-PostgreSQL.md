# Pyspark 

<details>
<summary>Prerequisite libraries</summary>
By default, Spark is case insensitive (change set spark.sql.caseSensitive true)

_code formatter for Jupyter lab_
> %load_ext lab_black

Pyspark and SQL API
```
from pyspark.sql import SQLContext
from pyspark.sql.types import *
from pyspark.sql import *
import pyspark.sql.functions as F

```
</details>



## 1. **Creating SparkSession**
<details>

```
Spark = SparkSession.builder()\
         .appName('')\
         .option('inferSchema', 'true')
         .option('header', 'ture')
         .csv('path') 
# if want to create a new session without reading files use .getOrCreate()
```


<p>in Sphynx just use<br />

```
from sphynx import sphynx

load_schema.(name of schema)
load_schema.ingame(spark, '', '', '')
```  
</details>


## 2. **createOrReplaceTempView()** 
<details>

<p>You can create table using this function and see it using SQL<br />

```
load_schema.**(spark, '', '', '', '', '')\
     .where()\
     .select()\
     .createOrReplaceTempView()

spark.sql(
   """
SELECT '', '', '' 
FROM 
GROUP BY
ORDER BY  
"""
).show(10, False).  #Setting False would show all the columns 
```

<p>But you can also directly see how the tables look like without having to actually create one! 
Use this when you just want to see the table or when you want to preprocess before throwing them to SQL!<br />

```
load_schema.**(spark, '', '', '', '', '')\
     .where()\
     .select()\
     .groupBy()\
     .orderBy()\
     .show(10, False)
```


*cf* You need to save a table with .createOrReplaceTempView in the separate line/cell if using SQL to use data from different sources!!
```
result = spark.sql("""
SELECT
FROM
GROUP BY
WHERE
""")
```
```
result.createOrReplaceTempView('result')
```
</details>


## 3. **.sort() vs. orderBy('', ascending = False), ORDER BY**
<details>

<p> .sort() <br />

```
load_schema.**(spark, '', '', '', '')\
    .where()\
    .select()\
    .groupBy()\
    .orderBy()\
    .sort(F.desc(''))\ # descending order (by default, it's ascending order)
    .show(10, False) 
```

<p> You can make it more neat with orderBy(''). By default, it is ascending order. <br />

```
load_schema.**(spark, '', '', '', '')\
    .where()\
    .select()\
    .groupBy()\
    .orderBy('', ascending = False)\ # descending order 
    .show(10, False) 
```


SQL version

```
ORDER BY sales DESC
```

</details>


## **4. .show(), limit()**

<details>

<p> .show() just reads the first n rows, which limit reads the whole data before showing it.
.limit()results in a new Dataframe. This is a transformation and does not perform collecting the data until executed such as calling .show() or limit(10).collect(). Specifying a limit is specifying that we only want to return the first 10 values in our dataframe instead of all the data.  <br />

```
load_schema.**(spark, '', '', '', '')\
    .where()\
    .select()\
    .groupBy()\
    .orderBy('', ascending = False)
    .limit(10)
    .show()           #instead you can just command .show(10, false) 
```
</details>


## 5. dropDuplicates(), DISTINCT, countDistinct()

<details>

<p> The difference between dropDuplicates and distinct function is due to _select_ but supports almost the same function. 'dropDuplicates' is used with pyspark queries and 'distinct' is used within select function.<br />

```
# .dropDuplicates()
load_schema.**(spark, ''. '', '', '', '')
    .select('', '').dropDuplicates()
    .createOrReplaceTempView()


# DISTINT - you can use this with 'selectExpr' without going to sql 
spark.sql(
    """
SELECT **, **, COUNT(DISTINCT **) as **
FROM **
GROUP BY
ORDER BY 
"""
).show(10, False)
```

<p> countDistinct is an aggregate function(agg), which returns the number of items in a group. This function returns the number of distinct elements in a group. This does not leave one but completely removes not distinct ones (Two James with same values - Remove James instead of removing one James and leaving the other same James)<br />

```
#countDistinct/sumDistint

load_schema.**(spark, '', '', '', '', '')
    .select()
    .groupBy('').agg(F.countDistinct(F.col('').alias(''))\
    .show(5, false)
```

<p> They all remove rows that have all the same values from each other and remain only one. <br />

</details>


## 6. selectExpr()

<details>

<p> We can treat selectExpr() as a simple way to build up complex expressions that create new DF. Also, we can specify aggregations(agg) over the entire DF. This shortens sql process <br />

```
load.schema.**(spark, '', '', '', '', '')\
    .selectExpr('*', '((A = B) as booleanResult')\
    .show()

load.schema.**(spark, '', '', '', '', '')\
    .selectExpr('avg(**)', 'count(distinct(**)) as CountDistinct')
    .show()
```

</details>


## 7. .agg

<details>

<p> Aggregating functions. It always comes after 'groupBy'. Using agg() function, you can calculate more than one aggregate(sum, count, avg, min, max etc.) at a time. <br /> 

```
#Example_1
load_schema.ingame(spark, '', '', '', '', '')\
    .select('', '', '', '').dropDuplicates()\
    .groupBy('', '').agg(F.count(F.col('accountId')).alias('Count'))\
    .orderBy('', ascending=False)\
    .show(10,False)


#Example_2
 .groupBy('department')\
 .agg(F.sum(F.col('salary').alias('SalarySum'),\
      F.avg(F.col('salary').alias('SalaryAvg'),\
 .where(F.col('') >= 50000)\
 .show()
```

Reference: https://sparkbyexamples.com/pyspark/pyspark-groupby-explained-with-example/

</details>


## 8. groupBy(GROUP BY), orderBy(ORDER BY)
<details>


1. groupBy: collect the identical data into groups on DF and perform aggregate functions on the grouped data. 

**cf)** You _cannot_ use show() on a GroupedData object _without using an aggregate function_. You need to do an aggregation function(e.g., sum, count, min, max, avg) after `groupBy()` to make more than one aggregation by the same key columns or it will give you an error like "AttributeError: 'GroupedData' object has no attribute 'error message'".


Or just don't use groupBy and orderBy and use it in SQL. 


```
.groupBy('date', 'Reason', 'Sub_Reason', 'AccountId')\

#You need to have agg()
.groupBy('date', 'Reason', 'Sub_Reason', 'AccountId').agg(F.count(F.col('AccountId'))).alias("Total"))\
```


<p>2. orderBy: provides same function as sort() - sort one or more columns (both are ascending by default)  <br />

`ASC/DESC` 
`asc_nulls_first()` 
`asc_nulls_last()`

```
.orderBy('', ascending = False)
```

</details>

## 9. OVER, PARTITION BY 

<details>


* OVER() determines the partitioning and ordering of a rowset before the associated window function is applied. You can use the OVER clause with functions to compute aggregated values. 

```
OVER (   
       [ <PARTITION BY clause> ]  
       [ <ORDER BY clause> ]   
       [ <ROW or RANGE clause> ]  
      )  
```


If you do not write anything in `OVER()` it will return the whole table with values you wanted to stitch to the table.

```
AVG(score) OVER() AS avg_score
```


* `PARTITION BY` + <COL_NAME> will aggregate based on designated COL_NAME. `PARTITION BY` is good for comparing values (Ann vs total_avg, Tom vs. total_avg) within the table.
```
load_schema.lobby(spark, '', '', '', '', '')\
    .select('date', 'Time', 'Type', 'Id').dropDuplicates()\
    .createOrReplaceTempView('ban')


# List the first value of 'Type' depending on 'date' and 'ID' then order by 'time'.
spark.sql(
   """
SELECT date, Type, COUNT(distinct ID) AS distinctID
FROM(
     SELECT 
        date, 
        ID, 
        FIRST_VALUE(Type) OVER(PARTITION BY date, ID ORDER BY Time) AS Type  #you can add DESC after ORDER BY
     FROM ban)

#showing only up to top two (you can change this)
WHERE Type <= 2
ORDERBY 
```


* `FIRST_VALUE()`, `LAST_VALUE()` function is a window function that returns the first/last value in an ordered partition of a result set. 

***

<p> Reference: <br />
<p>https://codingsight.com/grouping-data-using-the-over-and-partition-by-functions/ <br />
<p>https://docs.microsoft.com/en-us/sql/t-sql/queries/select-over-clause-transact-sql?view=sql-server-ver15 <br /> 
<p>https://www.sqlservertutorial.net/sql-server-window-functions/sql-server-first_value-function/ <br />

</details>

## 10. CASE, WHEN, ELSE, THEN, END

<details>

* `CASE` statement is SQL's way of handling `IF/THEN` logic. It is followed by at least one pair of `WHEN` and `THEN` statements.


Every `CASE` statement must end with the `END` statement.


* `ELSE` statement is optional. It captures values not specified in the `WHEN/THEN` statement.

```
Example_1

spark.sql(
   """
SELECT date, 
       COUNT(DISTINCT Account) AS CountAccount,
       COUNT(DISTINCT CASE WHEN os_loc = 'kr' THEN Account END) AS CountKrAccount,
       COUNT(DISTINCT CASE WHEN os_loc = 'kr' THEN Account END)/COUNT(DISTINCT Account) AS KRatio

FROM dfcreatedfromschema


#Example_2

SELECT player_name,
       weight,
       CASE WHEN weight > 250 THEN 'over 250'
            WHEN weight > 200 AND weight <= 250 THEN '201-250'
            WHEN weight > 175 AND weight <= 200 THEN '176-200'
            ELSE '175 or under' END AS weight_group
FROM benn.college_football_players
```
</details>


## 11. withColumnRenamed / alias / withColumn

<details>

* `withColumnRenamed()` rename DF columns. 

* `alias()` rename the data frame column while displaying its content

* `withColumn()` is a transformation function of DF which is used to change or update the value, convert the datatype of an existing. DF column, and add/create a new column.

```
# Change the datatype from string to integer 
.withColumn('salary', col('salary').cast('Integer'))

# Update the value of an existing column
.withColumn('salary', col('salary')*100)

# Create a new column from an existing column (Changes existing column)
.withColumn('CopiedColumn', col('salary')* -1)
> creates a new column “CopiedColumn” by multiplying “salary” column with value -1.

# Add a new column 
.withColumn('newColumn', lit('happy'))
> lit() function is used to add a constant value to a DF column
> if you accidentally put existing column then it updates the value of that column.

```

***
Reference: https://sparkbyexamples.com/pyspark/pyspark-withcolumn/

</details>


## 12.  row value regex - .split(), .regexp_replace(), rlike()/RLIKE

<details>

period is '//.'
white space '\\s' (all the white spaces '\\s+')
 
```
# ABCD_3_C - splits [0]: ABCD, [1]:3, [2]:C
.withColumn("vehicleId", F.split(F.col("vehicle.vehicleId"), "_")[0]) AS (if_you_want_to_name)\

# Regex for multiple conditions
.withColumn('vehicleId', F.split(F.col("vehicle.vehicleId", ",|:')[1])\ 

# Remove all the white spaces 
.regexp_replace('column name','s\\+', '')

# rlike
# not like 'customer:typeA'
.where((F.col('Account').rlike('customer:typeA') == False) 
# like 'customer:typeA'
.where(F.col('Account').rlike('customer:typeA')
```

</details>

## 13. .where (WHERE)
<details>
You can specify certain conditions that pyspark must meet when pulling out data.

```
#Pyspark
load_schema.ingame(spark, 'pc', 'live', 'Ban', '2021-02-01', '2021-02-01')\
       .select() \
       .groupBy().agg() \
       .where(CountLog > two) \
       .show(10, False)

#SQL
sql.spark("""
SELECT check.*, result.*
FROM
GROUP BY
LEFT JOIN
ON
WHERE two > 1 
""")

#applying to multiple columns 
WHERE COALESCE (cheat.VictimPing, cheat.HitLocDiff, cheat.VictimLocDiff2D, cheat.VictimLocDiffZ) IS NOT NULL
```
</details>

## 14. CROSS JOIN, UNION

<details>

* `.crossJoin` or `CROSS JOIN` is used to generate a paired combination of each row of the first table with each row of the second table. This join type is also known as cartesian join.

```
MeanName.crossJoin(DrinkName)
```


`CONCAT_WS` provides function to create table with more meaningful features such as 'Omelet-Orange Juice' and the column name to be MenuList.

```
SELECT CONCAT_WS('-',MealName,DrinkName) AS MenuList
FROM Meals 
CROSS JOIN Drinks
```



* `Union` method of the DataFrame is used to combine two DataFrame’s of the same structure/schema (combining rows). If schemas are not the same it returns an error. Union eliminates the duplicates but UnionAll combines two datasets including duplicate records. But, in spark both behave the same and use DataFrame duplicate function to remove duplicate rows (UNION ALL is deprecated in Spark).

```
.union('') or UNION 

```
</details>

## 15. LAG(), LEAD()

<details>

* `LAG` let you query multiple rows in a table and do calculation. It returns values from a previous row in the table. In contrast, `LEAD` function allow you to return value from the next row. 
```
#LAG()
#result 1
SELECT dept_id, last_name, salary,
       LAG (salary,1) OVER (ORDER BY salary) AS lower_salary
FROM employees
 
#result 2
SELECT dept_id, last_name, salary,
       LAG (salary,1) OVER (PARTITION BY dept_id ORDER BY salary) AS lower_salary
FROM employees

#dates
datediff(to_date(logindate), LAG(to_date(logindate)) OVER(PARTITION BY user ORDER BY logindate)

#result 3
SELECT dept_id, last_name, salary,
       LAG (salary,1) OVER (PARTITION BY dept_id ORDER BY salary) AS lower_salary
FROM employees

#LEAD()
SELECT dept_id, last_name, salary,
       LEAD (salary,1) OVER (PARTITION BY dept_id ORDER BY time) AS next_highest_salary_bytime
FROM employees
```
</details>

## 16. WHERE LIKE 

<details>

* Select rows containing certain values in SQL with `like` 

* % : Any string of zero or more characters.
* _ : Any single character 
    (ex. WHERE au_fname LIKE '_ean' -> Dean, Sean)
* [] : Any single character within the specified range ([a-f]) or set ([abcdef]) 
    (ex. WHERE au_lname LIKE '[C-P]arsen' -> Carsen, Larsen, Karsen)
* [^] : Any single character _**not**_ within the specified range ([^a-f]) or set ([^abcdef])
    (ex. WHERE au_lname LIKE 'de[^l]%' -> all author last names starting with de and where the following letter isn't l)
```
# Select values that contain 'happy_friday'

SELECT date,type
FROM table
WHERE reason Like '%happy_friday%'
GROUP BY 1,2

```
</details>

## 17. collect_set , collect_list
<details>
When you make extract values that satisfy multiple values from one column you can use **collect_set** or **collect_list**.

* collect_set: Returns a set of objects with duplicate elements eliminated.
* collect_list: Returns a list of objects with duplicates.
```
spark.sql("""
    select date, session_id, accountId, collect_set(cheatType) as CollectCheat
    from (
        select date, session_id, character.accountId, cheatType
        from cheat
        where cheatType = 'abc' and
            regexp_extract(description, 's:a:([^|]+)', 1) = 'false' and
            regexp_extract(description, 'i:b:([^|]+)', 1) = 0 and 
            regexp_extract(description, 's:c:([^|]+)', 1) = 'abcdefg'
        union all
        select distinct date, session_id, character.accountId, cheatType
        from cheat
        where cheatType == 'pear'
        union all
        select distinct date, session_id, character.accountId, cheatType
        from cheat
        where cheatType == 'apple')
    group by 1,2,3
""").show()
>>> CollectCheat  [abc, pear, apple] 
# if it was collect_list, duplicated elements are formed into list ->  [abc, abc, pear, apple, apple]   
```
Selecting accounts that has all three elements('abc', 'apple', 'pear')

```
spark.sql("""
select distinct date, AccountId, 'everything' as Reason
from(
    select date, session_id, accountId, collect_set(cheatType) as CollectCheat
    from (
        select date, session_id, character.accountId, cheatType
        from cheat
        where cheatType = 'abc' and
            regexp_extract(description, 's:a:([^|]+)', 1) = 'false' and
            regexp_extract(description, 'i:b:([^|]+)', 1) = 0 and 
            regexp_extract(description, 's:c:([^|]+)', 1) = 'abcdefg'
        union all
        select distinct date, session_id, character.accountId, cheatType
        from cheat
        where cheatType == 'pear'
        union all
        select distinct date, session_id, character.accountId, cheatType
        from cheat
        where cheatType == 'apple')
    group by 1,2,3
    having size(CollectCheat) = 3
)
```

</details>

## 18. Percent To Total from the same table
<details>

* You can compute the percentage of certain value from the whole within the same table by using this query: 
`sum()/sum(sum()) over()`

```
spark.sql("""
select totalchanges, round(sum(totalusers)*100 /sum(sum(totalusers)) over (),3) as percentage
from(
    select totalchanges, count(userId) as totalusers
    from table
    group by 1)
group by 1
order by 1 desc
""").show(100)
```

</details>

## 19. Read csv file to sparkDataframe & Spark DF to Pandas DF
<details>

* first find your absolute path and see what is in your current directory. If there is a file you want proceed and if not, load your file to your current working directory. 

```
cwd = os.getcwd()  # Get the current working directory (cwd)
files = os.listdir(cwd)  # Get all the files in that directory
print("Files in %r: %s" % (cwd, files))
```

* Change pandas dataframe to spark dataframe
```
pddf = pd.read_csv("file.csv", names=['user'])
df = spark.createDataFrame(pddf)
df.show()
df.printSchema()
```

* If you want to join other table using SQL, you first need to create global table! Then retrieve the table using 'global_temp.' API. 
```
df.createOrReplaceGlobalTempView('df')

result = spark.sql("""
SELECT user, language, IFNULL(COUNT(customer),0) AS Countustomer
FROM(
    SELECT user, customer 
    FROM global_temp.df
    LEFT JOIN reported 
    ON df.user = reported.customer) AS A
LEFT JOIN lang
ON A.user = lang.accountid
GROUP BY 1,2
""")
```

* Converting Spark DF to Pandas df 

```
df = spark.sql().toPandas()
```

</details>

***
<details>
Reference: 

https://www.sqlshack.com/sql-cross-join-with-examples/

https://sparkbyexamples.com/spark/spark-dataframe-union-and-union-all/

https://www.techonthenet.com/sql_server/functions/lag.php

</details>