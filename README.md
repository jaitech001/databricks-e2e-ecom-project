# Databricks E2E Ecommerce Project

To read a CSV file into a Spark DataFrame using PySpark, the spark.read.csv() method is utilized. This method offers various options to customize the reading process.

*Basic CSV Reading:*
The simplest way to read a CSV file is by providing its path to the csv() method:
Python

```
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("ReadCSV").getOrCreate()

df = spark.read.csv("path/to/your/file.csv")
df.show()
```
By default, Spark will infer the schema and assign column names like _c0, _c1, etc. All columns will be treated as strings initially.

*Reading with Options:*
To handle headers, infer schema, and specify delimiters, you can use the option() method or provide keyword arguments directly to csv():
```
Python

# Option 1: Using option()
df_with_options = spark.read.format("csv") \
    .option("header", "true") \
    .option("inferSchema", "true") \
    .option("sep", ",") \
    .load("path/to/your/file.csv")

# Option 2: Using keyword arguments
df_with_kwargs = spark.read.csv(
    "path/to/your/file.csv",
    header=True,
    inferSchema=True,
    sep=","
)

df_with_options.printSchema()
df_with_kwargs.show()
```

*Commonly Used Options:*
header: Set to True if the first row of the CSV file contains column headers.
inferSchema: Set to True to enable Spark to automatically detect the data types of the columns. This requires an additional pass over the data.
sep: Specifies the delimiter character used in the CSV file (e.g., ,, ;, \t).
mode: Controls how malformed records are handled. Options include PERMISSIVE (default), DROPMALFORMED, and FAILFAST.
nullValue: Specifies a string that should be interpreted as a null value.
dateFormat: Defines the format for parsing date strings.

*Example with Explicit Schema:*
For better control and performance, it is often recommended to define the schema explicitly instead of relying on inferSchema:

```
Python

from pyspark.sql.types import StructType, StructField, StringType, IntegerType

schema = StructType([
    StructField("name", StringType(), True),
    StructField("age", IntegerType(), True),
    StructField("city", StringType(), True)
])

df_with_schema = spark.read.csv(
    "path/to/your/file.csv",
    header=True,
    schema=schema
)

df_with_schema.printSchema()
df_with_schema.show()
```
This approach ensures correct data types and avoids the overhead of schema inference.

The .explain() method in PySpark DataFrames provides a way to inspect the execution plan of a DataFrame operation. It reveals the various stages Spark will go through to compute the result of a query or transformation, without actually executing the action. This is crucial for performance tuning and understanding how Spark optimizes operations.

```
filtered_df.explain(mode="extended") # Shows logical, optimized logical, and physical plans
filtered_df.explain(mode="codegen") # Shows the Java code generated for the plan
filtered_df.explain(mode="formatted") # Provides a more readable, formatted output
```