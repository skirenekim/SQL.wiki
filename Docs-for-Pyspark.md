# Pyspark 

<details>
<summary>Prerequisite libraries</summary>
By default, Spark is case insensitive (change set spark.sql.caseSensitive true)


_code formatter for Jupyter lab_
> %load_ext lab_black

Pyspark and SQL API
```
from pyspark.sql.types import*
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
</details>




## 3. **.sort() vs. orderBy('', ascending = False)**
<details>

<p> .sort() <br />

```
load_schema.**(spark, '', '', '', '')\
    .where()\
    .select()\
    .groupBy()\
    .orderBy()\
    .sort(F.desc(''))\ # descending order acsd for ascending order 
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


## 5. dropDuplicates(), distinct, countDistinct()

<details>

<p> The difference between dropDuplicates and distinct function is due to _select_ but supports almost the same function. 'dropDuplicates' is used with pyspark queries and 'distinct' is used within select function.<br />

```
# .dropDuplicates()
load_schema.**(spark, ''. '', '', '', '')
    .select('', '').dropDuplicates()
    .createOrReplaceTempView()


# distinct - you can use this with 'selectExpr' without going to sql 
spark.sql(
    """
SELECT **, **, count(distinct **) as **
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

<p> Aggregating functions. It always comes after 'groupBy'. <br /> 

```
load_schema.ingame(spark, '', '', '', '', '')\
    .select('', '', '', '').dropDuplicates()\
    .groupBy('', '').agg(F.count(F.col('accountId')).alias('Count'))\
    .orderBy('', ascending=False)\
    .show(10,False)

```

</details>


## 8. groupBy(GROUP BY), orderBy(ORDER BY), partitionBy

<details>

<p>groupBy: collect the identical data into groups on DF and perform aggregate functions on the grouped data 
7. END

9. withColumnRenamed/ withColumn / alias(rename the data frame column while displaying its content)

10. column name regex 