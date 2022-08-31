To find out how to contribute, please join the slack and drop Edwin Chan a message or join the #feat-spark-profiling channel!
* [Slack](https://join.slack.com/t/pandas-profiling/shared_invite/zt-oe5ol4yc-YtbOxNBGUCb~v73TamRLuA)
* [Working branch](https://github.com/pandas-profiling/pandas-profiling/tree/spark-branch) 
* Overview of [design](https://viewer.diagrams.net/?tags=%7B%7D&target=blank&highlight=0000ff&edit=_blank&layers=1&nav=1&title=pandas_profiling_architecture_describe#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1jyIwE3mGTwWeInV_Gr0T5tpCzheLFh73%26export%3Ddownload) (To view, comment)
* See [Github Projects](https://github.com/pandas-profiling/pandas-profiling/projects/3) for open issues! To get an issue assigned, please speak to Edwin on the slack channel! 

## Rough Timeline (anddd this is outdated)

* Oct 21 - build MVP features - config injection, describe Categorical/TimeStamp
* Oct/Nov 21 - testing and optimisation
* Early Dec 21 - release!

## New Timeline

* beta release asap (Q1 2022)

____ 
## Objective 
Enable pandas-profiling to use a spark backend in order to profile spark dataframes

## General Constraints 
* **Use native spark opts** - As much as possible, use spark.sql and native spark dataframe functions. Do not bring data to local - because if we can, we could just use .toPandas() and apply the usual profile report.
* **Do not overload user's spark server** - Also, we need to assume that we can only perform read operations on the spark dataframe, and not modifying/write functions so as not to inadvertently crash the user's spark server.

## Broad implementation goal 
We will try our best to replace all functions that operate on a pandas dataframe to spark functions operating on spark dataframe, without interfering with the rest of the result flow. This ensures that we can retain as much of the config builder, report builder, and visualisation code as possible.

## Implementation Strategy and Outline

1. Build Features
 * Configurations
 * Column Level Profiling
 * Table level
2. Optimisations and Testing 
3. Release, bug fixes, reprioritize tasks 

## Getting Started

* Pull spark-branch - https://github.com/pandas-profiling/pandas-profiling/tree/spark-branch. 
* There is an [example.py](https://github.com/pandas-profiling/pandas-profiling/blob/spark-branch/tests/backends/spark_backend/example.py) file in tests/backends/spark_backend/ that should run.
* if you face an import pandas_profiling.utils.str error, you will need to update to the latest version of spark-branch -> https://github.com/pandas-profiling/pandas-profiling/commit/4366508a6d197e88a90f35bb7749447cc44a2bd9
* You will also need to change the sparkmon parameter `weburl = "http://<YOUR.IP.ADDRESS>:4040"` to your own ipaddress (e.g http://125.64.23.10:4040) to use sparkmonitoring tools

______
## Design Overview

Ref [design diagram](https://drive.google.com/file/d/1jyIwE3mGTwWeInV_Gr0T5tpCzheLFh73/view?usp=sharing)

______
## Implementation Details
##### Configurations (See [Configurations](https://drive.google.com/file/d/1jyIwE3mGTwWeInV_Gr0T5tpCzheLFh73/view?usp=sharing)) 
We need to properly set spark default configurations and inject it during profile time 

| Description Functions     | Progress|
|---------------------------| -----|
|Config injection |[In progress](https://github.com/pandas-profiling/pandas-profiling/projects/3)|

##### Column Level Profiling (See [Column Level Profiling](https://drive.google.com/file/d/1jyIwE3mGTwWeInV_Gr0T5tpCzheLFh73/view?usp=sharing))

A explanation on types : The pandas-profiling libraries uses the visions typing system, which maps spark types to more generic type objects (i.e. [spark TimestampType](https://spark.apache.org/docs/latest/api/python/reference/api/pyspark.sql.types.TimestampType.html) -> [visions DateTime](https://github.com/dylan-profiler/visions/blob/master/src/visions/backends/spark/types/datetime.py) type). The full list of visions types can be found [here](https://github.com/dylan-profiler/visions/tree/9da912b0e18f2fab49ae8fb0eb1d48271cefef8b/src/visions/backends/spark/types). This enables us to perform generic operations using visions types (without worrying about how it's implemented). The table below describes the status of profiling for native spark types and their respective visions map type.

|Spark type| Visions type| Description Functions     | Progress|
|-------|------------------|---------------------------| -----|
|All types| Unsupported | describe_counts|done|
|All types| Unsupported | describe_generic|done|
|All types| Unsupported | describe_supported |done|
|Spark numeric types| Numeric| describe_numeric_1d|done|
|TimestampType| DateTime| describe_date_1d    |[In progress](https://github.com/pandas-profiling/pandas-profiling/projects/3)|
|DateType| Nil (not in visions)| Nil - not till supported by visions|Nil||
|String types (StringType,VarcharType,Chartype)| Categorical| describe_categorical_1d|[In progress](https://github.com/pandas-profiling/pandas-profiling/projects/3)|
|Nested types (ArrayType,MapType)| Categorical| describe_categorical_1d|[In progress](https://github.com/pandas-profiling/pandas-profiling/projects/3)|
|BinaryType| Categorical| describe_categorical_1d|[In progress](https://github.com/pandas-profiling/pandas-profiling/projects/3)|
|BooleanType| Boolean| nil      | done|


##### Table Level Profiling (See [Table Level Profiling](https://drive.google.com/file/d/1jyIwE3mGTwWeInV_Gr0T5tpCzheLFh73/view?usp=sharing))

| Description Functions     | Progress| 
|---------------------------| -----|
|Correlations - Spearman|done|
|Correlations - Pearson|done|
|Correlations - Phi-K|[help wanted!](https://github.com/pandas-profiling/pandas-profiling/projects/3)|
|Correlations - Cramer's V|[help wanted!](https://github.com/pandas-profiling/pandas-profiling/projects/3)|
|Correlations - Kendall's|[help wanted!](https://github.com/pandas-profiling/pandas-profiling/projects/3)|
|Scatterplot|[help wanted!](https://github.com/pandas-profiling/pandas-profiling/projects/3)|
|Table stats|done|
|Missing - bar |done|
|Missing - dendrogram |[help wanted!](https://github.com/pandas-profiling/pandas-profiling/projects/3)|
|Missing - heatmap |[help wanted!](https://github.com/pandas-profiling/pandas-profiling/projects/3)|
|Missing - matrix|[help wanted!](https://github.com/pandas-profiling/pandas-profiling/projects/3)|
|Sample|done|
|Duplicates|done|
|Alerts|done|

## Specific software patterns

### multimethod - backend multi-dispatcher/switcher

The [multimethod library](https://pypi.org/project/multimethod/) is the main dispatcher for allowing a function to decide if it should use the pandas or spark implementation of a function. This allows us to abstract the implementation and underlying engine of a function (spark functions vs pandas functions) from how its called (see [get_series_descriptions](https://github.com/pandas-profiling/pandas-profiling/blob/4366508a6d197e88a90f35bb7749447cc44a2bd9/src/pandas_profiling/model/describe.py#L72) and their respective implementations in [pandas](https://github.com/pandas-profiling/pandas-profiling/blob/4366508a6d197e88a90f35bb7749447cc44a2bd9/src/pandas_profiling/model/pandas/summary_pandas.py#L54) and [spark](https://github.com/pandas-profiling/pandas-profiling/blob/4366508a6d197e88a90f35bb7749447cc44a2bd9/src/pandas_profiling/model/spark/summary_spark.py#L60))