To find out how to contribute, please join the slack!
* Slack (pandas-profiling): https://join.slack.com/t/pandas-profiling/shared_invite/zt-hfy3iwp2-qEJSItye5QBZf8YGFMaMnQ
* Working branch (to rebase to main lib soon): https://github.com/pandas-profiling/pandas-profiling/tree/spark-branch
* [Overview of design](https://drive.google.com/file/d/1jyIwE3mGTwWeInV_Gr0T5tpCzheLFh73/view)

### Objective 
Enable pandas-profiling to use a spark backend in order to profile spark dataframes


### Progress


Phases : 
1. [Here] Refactor and implement GenericDataFrame and GenericSeries to enable backend switching, and get library working with 
2. Refactor and Implement Correlations to enable backend switching
3. Develop Spark backends for GenericDataframe and Generic Series
4. Develop Correlations backend for spark

### General Constraints 
* As much as possible, use spark.sql and native spark dataframe functions. Do not bring data to local - because if we can, we could just use .toPandas() and apply usual profile report.
* Also, we need to assume that we can only perform read operations on the spark dataframe, and not modifying/write functions so as not to inadvertently crash the user's spark server.

### Broad implementation goal 
We will try our best to replace all functions that operate on a pandas dataframe to spark functions operating on spark dataframe, without interfering with the rest of the result flow. This ensures that we can retain as much of the config builder,report builder and visualisation code as possible.

To do this, we can identify the main calls that actually operate on the dataframe itself in the ProfileReport, and modify only these functions. They are :

    1. describe_df(self.title, self.df, self._sample) 
    2. hash_dataframe(df)
    3. preprocess(df)
    

For describe_df(self.title, self.df, self.\_sample) : we will need to replace all pandas functions within to spark functions. The specific proposed is outlined below. 

For hash_dataframe(df), we will need to figure out a way to generate a hash a spark dataframe (still unsure about this)

For preprocess(df), this method modifies the original dataframe. Since we probably can't do this on spark efficiently (modify and write into spark backend), I'd propose to not rewrite this function for spark.


### Considerations

#### Native spark functions, or koalas APIs? 

Need to explore how rich the koalas APIs are, and whether they are able to probably express most of what we need to do. Would it be ok if some functions are in koalas while others are in spark calls?

### Testing framework

Use pyspark containers to run CI tests - https://hub.docker.com/r/godatadriven/pyspark
TO-DO write tests and testing framework
 
### Implementation Analysis

In the following implementation section, we map out the actual operations and function calls that need to be replaced. There are 7 inner function calls within describe() that we will need to modify. These functions are the main profiling tools and would comprise the main bulk of the work. We have to look at each function and their nested funtion calls, and recursively do the same analysis for every nested function call.

How the section is indexed - the 7 main functions of describe :
* 1. get_series_descriptions(df, pbar) 
* 2. calculate_correlation(df, variables, correlation_name)
* 3. get_scatter_matrix(df, variables)
* 4. get_table_stats(df, variable_stats)
* 5. get_missing_diagrams(df, table_stats)
* 6. get_sample(df)
* 7. get_duplicates(df, supported_columns)

These are indexed from 1-7. Nested function calls are given a further indexing of 1.1, 2.3.1  etc... the root describe function is given the index 0. .

### Implementation [WIP]
____

#### 0. def describe(title: str, df: pd.DataFrame, sample: Optional[dict] = None) -> dict:
    """Calculate the statistics for each series in this DataFrame.
    from pandas_profiling.models.describe.py
    Args:
        title: report title
        df: DataFrame.
        sample: optional, dict with custom sample

    Returns:
        This function returns a dictionary containing:
            - table: overall statistics.
            - variables: descriptions per series.
            - correlations: correlation matrices.
            - missing: missing value diagrams.
            - messages: direct special attention to these patterns in your data.
            - package: package details.
    """
Signature Changes : 
We will likely need to get a copy of the dataframe as well as the SparkSession object so that we can run spark.sql("...") functions

Pandas to Spark Changes (old -> new) :
* df.columns -> GenericDataframe.get_columns
* df.empty -> GenericDataframe.is_empty

Function calls:
* 1. [✓] get_series_descriptions(df, pbar) 
* 2. [✓] calculate_correlation(df, variables, correlation_name)
* 3. [✓] get_scatter_matrix(df, variables)
* 4. [✓] get_table_stats(df, variable_stats)
* 5. [✓] get_missing_diagrams(df, table_stats)
* 6. [✓] get_sample(df)
* 7. [✓] get_duplicates(df, supported_columns)
 
Final Implementation Plan : 
TO-DO

___


#### 1. def get_series_descriptions(df, pbar):
""" this function is mainly a wrapper around describe_1d
from _pandas_profiling.models.summary.py_"""

Pandas to Spark Changes (old -> new) :
* None 

Function calls :
* 1.1 describe_1d


____

#### 1.1 def describe_1d(series: pd.Series) -> dict:
    """Describe a series (infer the variable type, then calculate type-specific values).
    from pandas_profiling.models.summary.py

    Args:
        series: The Series to describe.

    Returns:
        A Series containing calculated series description values.
    """
    
Pandas to Spark Changes (old -> new) :
* series.fillna(np.nan) -> GenericSeries.fillna

Function Calls :
* 1.1.1 [✓] get_var_type(series)
* 1.1.2 [✓] describe_counts(series, summary)
* 1.1.3 [✓] describe_supported(series, summary)
* 1.1.4 [✓] describe_unsupported(series, summary)

__Function calls that will be refactored as methods in GenericSeries__ 
* histogram_compute(finite_values, n_unique, name="histogram")
* numeric_stats_pandas(series: pd.Series)
* numeric_stats_numpy(present_values)
* describe_numeric_1d(series: pd.Series, series_description: dict)
* describe_date_1d(series: pd.Series, series_description: dict)
* describe_categorical_1d(series: pd.Series, series_description: dict)
* describe_url_1d(series: pd.Series, series_description: dict)
* describe_file_1d(series: pd.Series, series_description: dict) 
* describe_path_1d(series: pd.Series, series_description: dict) 
* describe_image_1d(series: pd.Series, series_description: dict)
* describe_boolean_1d(series: pd.Series, series_description: dict)


____
#### 1.1.1 def get_var_type(series)
    """Get the variable type of a series.
    from pandas_profiling.models.summary.py

    Args:
        series: Series for which we want to infer the variable type.

    Returns:
        The series updated with the variable type included.
    """
    

Pandas to Spark Changes (old -> new) :
get_var_types will be refactored into a GenericSeries.determine_type() function that will attempt to automatically determine the type of that series and contain the old is_numeric, is_boolean functions

Function calls :
* [Refactored into new class GenericSeries] get_counts(series)
* [Refactored into new class GenericSeries] is_boolean(series, series_description)
* [Refactored into new class GenericSeries] is_numeric(series, series_description)   
* [Refactored into new class GenericSeries] is_date(series)
* [Refactored into new class GenericSeries] is_url(series, series_description)
* [Refactored into new class GenericSeries] is_path(series, series_description)

#### 1.1.2 def describe_counts(series, summary)

This function counts the frequencies of occurences per value:

[Spark Example](https://stackoverflow.com/questions/42451189/how-to-calculate-the-counts-of-each-distinct-value-in-a-pyspark-dataframe) 
```
import pandas as pd
import pyspark.sql.functions as F

n = 10
colm = 'variable'
return pd.DataFrame(spark_df.select(colm).groupBy(colm).count().orderBy(F.desc_nulls_first("count")).head(n),columns=["value","count"]) 
```

#### 1.1.3 def describe_supported(series: pd.Series, series_description: dict) -> dict:

        """Describe a supported series.
        Args:
            series: The Series to describe.
            series_description: The dict containing the series description so far.
        Returns:
            A dict containing calculated series description values.
        """

        length -> GenericSeries.get_count()
        count -> GenericSeries.get_count(exclude_nan=True)
        
Pandas to Spark Changes (old -> new) :
length -> GenericSeries.get_count()
count -> GenericSeries.get_count(exclude_nan=True)


#### 1.1.4 def describe_unsupported(series: pd.Series, series_description: dict):
        """Describe an unsupported series.
        Args:
            series: The Series to describe.
            series_description: The dict containing the series description so far.
        Returns:
            A dict containing calculated series description values.
        """
Pandas to Spark Changes (old -> new) :
length -> GenericSeries.get_count()
count -> GenericSeries.get_count(exclude_nan=True)
series.memory_usage(deep=config["memory_deep"].get(bool)) -> GenericSeries.get_memory_usage()
____ 


#### 2 def calculate_correlation( df: pd.DataFrame, variables: dict, correlation_name: str) -> Union[pd.DataFrame, None]:
    """Calculate the correlation coefficients between variables for the correlation types selected in the config
        (pearson, spearman, kendall, phi_k, cramers).

        Args:
            variables: A dict with column names and variable types.
            df: The DataFrame with variables.
            correlation_name:

        Returns:
            The correlation matrices for the given correlation measures. Return None if correlation is empty.
        """
Pandas to Spark Changes (old -> new) : 
New strategy, wrap around GenericDataFrame correlate_X functions to simplify correlations 

```
def calculate_correlation( df: pd.DataFrame, variables: dict, correlation_name: str) -> Union[pd.DataFrame, None]:
    correlation_mapping = {
    "pearson": df.correlate_pearson, 
    "spearman" : df.correlate_spearman, 
    "kendall" : df.correlate_kendall, 
    "phi_k" : df.correlate phik, 
    "cramers" : df.correlate_spearman 
    }

    corr_function = correlation_mapping[correlation_name]

    return corr_function(variables)
```
___
#### 3. get_scatter_matrix(df, variables):
Pandas to Spark Changes (old -> new) : 
* df.dropna(subset=continuous_variables) -> GenericDataframe.dropna
* for x in targets... ... \ scatter_pairwise(df[x], df[y], x, y) -> GenericDataframe.get_scatter_matrix


___
#### 4. get_table_stats(df, variable_stats)
Pandas to Spark Changes (old -> new) :
* len(df) -> GenericDataframe.count 
* len(df.columns) ->  len(GenericDataframe.get_columns)
* df.duplicates() -> GenericDataframe.get_duplicates
____ 
#### 5. get_missing_diagrams
Missing diagrams relies heavily on the missingno library for plotting -> probably need to find a replacement library that does this well for spark
Perhaps using koalas libraries will work here
* To-do - PRs to missingno to enable using a spark backend

____ 
#### 6. get_sample(df):

* random `number = 10; df.sample(withReplacement=False, number / df.count)`
* head: `df.head(n)`
* tail: unavailable out of the box
https://spark.apache.org/docs/2.1.0/api/python/pyspark.sql.html

____ 

#### 7. get_duplicates(df: pd.DataFrame, supported_columns) -> Optional[pd.DataFrame]
* df.duplicated(subset=supported_columns, keep=False)
                .groupby(supported_columns)
                .size()
                .reset_index(name="count")
                .nlargest(n_head, "count")
                -> 
                GenericDataframe.get_duplicates().groupby().getlargest()
____ 

## New Class - GenericDataFrame

### GenericDataFrame [Abstract Class]
Abstract implementation of DataFrame that encapsulates the underlying dataframe (whether its pandas or spark), and depending on the concrete class calls the correct set of functions for that dataframe type. This makes it simple to add new backends as we would just need to create a new concrete DataFrame class (ie KoalasDataFrame) that subclasses this base class and implements all the methods within and it would be profiled seamlessly within the usual workflow.

__Attributes__
* df - {pandas.DataFrame, pyspark.DataFrame},actual dataframe provided
* type - {"pandas","spark"}

__Methods__
* get_columns - get columns of dataframe
* count - get number of rows in dataframe  (-> mimics spark df.count() syntax, and __len__ implementation below mimics python syntax)
* is_empty - determine if dataframe is empty
* get duplicates - get columns that are duplicated of dataframe 
* dropna - return dataframe with all nans droped
* [propose as function] get_scatter_matrix - get scatter matrix of dataframe
* groupby - return groupby function over a few columns

* __len__ - return .count function



## Implementations of GenericDataFrame
### PandasDataFrame(GenericDataFrame) [Concrete Class]
contains concrete implementations of the GenericDataFrame for pandas bindings 

Example Function Implementation
```
def get_columns(self):
    return df.columns
```

### SparkDataFrame(GenericDataFrame) [Concrete Class]
contains concrete implementations of the GenericDataFrame for spark bindings 

Example Function Implementation
```
def get_columns(self):
    return df.schema.names
```



____
## New Class - GenericSeries

### GenericSeries [Abstract Class]
Similar to GenericDataFrame, but for the series within the dataframe. Contains functions to profile and compute the series properly.

Attributes
* series - underlying series object 
* series_description - dictionary that contains series info
* type -> str, "numeric","boolean"... etc, or None, determined using class method determine_type
* backend -> {"spark","pandas"}

Methods
* determine_type [class method] [largely depend on visions for these functions]
    - replaces get_var_type function, determines the type of the column series using functions like is_boolean, is_numeric.
    - Inner Scoped Functions : 
        - is_boolean
        - is_numeric
        - is_date
        - is_url
        - is_path
        - is_image
* get_counts(exclude_nan=True) 
    * returns the count of the column
    - having the exclude_nan function removes the need to create another get_count_without_nan function
* fillna
    - for pandas .fillna, for spark, likely lazily replace nan here
* get_memory_usage
* histogram_compute 

## Implementations of GenericSeries
### SparkSeries(GenericSeries) [Concrete Class]
Unique Attributes 

Unique Methods
* histogram_compute -(likely use sparkHistogrammer here)ns

### PandasSeries(GenericSeries) [Concrete Class]

Unique Attributes
* implementation_type -> {"pandas", "numpy"}

Unique Methods
* get_numeric_stats - if implementation_type == "pandas

## New Class - BaseCorrelation
### BaseCorrelation [Abstract Class]

* use singledispatchmethod library to enable singledispatchmethod for python version < 3.8
```
@singledispatchmethod
def correlate_pearson(self,arg):
    raise Exception("Not Implemented for Backend")
    
@correlate.register(Spark.DataFrame)
def correlate_pearson(self,arg):
    """
    Actual correlation implementation for spark
    """
    
@correlate.register(pandas.DataFrame)
def correlate_pearson(self,arg):
```
### SpearmanCorrelation [Abstract Class]
### PearsonCorrelation [Abstract Class]
### CramerCorrelation [Abstract Class]
### KendallCorrelation [Abstract Class]
### PhiKCorrelation [Abstract Class]

Some correlation resources : 
  * correlate_pearson, correlate_spearman- https://spark.apache.org/docs/latest/api/python/_modules/pyspark/ml/stat.html#Correlation
  * correlate_phik - using phik, podmon and sparkhistogrammar libraries https://nbviewer.jupyter.org/github/kaveio/phik/blob/master/python/phik/notebooks/phik_tutorial_spark.ipynb
  * correlate_cramers, correlate_kendall - #TO-DO
____



