To find out how to contribute, please join the slack and drop Edwin Chan a message!
* Slack (pandas-profiling): https://join.slack.com/t/pandas-profiling/shared_invite/zt-hfy3iwp2-qEJSItye5QBZf8YGFMaMnQ
* Working branch (to rebase to main lib soon): https://github.com/pandas-profiling/pandas-profiling/tree/spark-branch
* Overview of [design](https://drive.google.com/file/d/1jyIwE3mGTwWeInV_Gr0T5tpCzheLFh73/view?usp=sharing) (To view, comment)

____ 
## Objective 
Enable pandas-profiling to use a spark backend in order to profile spark dataframes

## Progress

* Tracked in [Github Projects](https://github.com/pandas-profiling/pandas-profiling/projects/3)

## General Constraints 
* As much as possible, use spark.sql and native spark dataframe functions. Do not bring data to local - because if we can, we could just use .toPandas() and apply usual profile report.
* Also, we need to assume that we can only perform read operations on the spark dataframe, and not modifying/write functions so as not to inadvertently crash the user's spark server.

## Broad implementation goal 
We will try our best to replace all functions that operate on a pandas dataframe to spark functions operating on spark dataframe, without interfering with the rest of the result flow. This ensures that we can retain as much of the config builder,report builder and visualisation code as possible.

## Implementation Strategy and Outline

1. Build Features
 * Configurations
 * Column Level Profiling
 * Table level
2. Optimisations and Testing 
3. Release, bug fixes, redesign for next fix 

______
## Implementation Details
##### Configurations (See [Configurations](https://drive.google.com/file/d/1jyIwE3mGTwWeInV_Gr0T5tpCzheLFh73/view?usp=sharing)) 
We need to properly set spark default configurations and inject it during profile time 

Progress : #TODO | issue tracking : #TODO 

##### Column Level Profiling (See [Column Level Profiling](https://drive.google.com/file/d/1jyIwE3mGTwWeInV_Gr0T5tpCzheLFh73/view?usp=sharing))

| Native spark type| Visions type map | Description Functions     | Progress| Issue tracking|
|------------------|------------------|---------------------------| -----|-----|
| Header      | Unsupported | describe_counts, describe_generic, describe_supported  |done||
| Spark numeric types (ByteType,ShortType,IntegerType,LongType,FloatType,DoubleType,DecimalType)| Numeric| describe_numeric_1d|done||
| TimestampType,DateType| DateTime| describe_date_1d      |||
| StringType,VarcharType,Chartype, ArrayType, MapType, BinaryType| Categorical| describe_categorical_1d|||
| BooleanType| Boolean| And more      |||
| Nil for now| URL| describe_url_1d|||
| Nil for now| Path| describe_path_1d|||
| Nil for now| File| describe_file_1d      |||
| Nil for now| Image| describe_image_1d      |||



##### Table Level Profiling (See [Table Level Profiling](https://drive.google.com/file/d/1jyIwE3mGTwWeInV_Gr0T5tpCzheLFh73/view?usp=sharing))


Progress : #TODO | issue tracking : #TODO 

