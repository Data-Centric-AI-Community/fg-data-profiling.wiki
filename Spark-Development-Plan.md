To find out how to contribute, please join the slack and drop Edwin Chan a message!
* Slack (pandas-profiling): https://join.slack.com/t/pandas-profiling/shared_invite/zt-hfy3iwp2-qEJSItye5QBZf8YGFMaMnQ
* Working branch (to rebase to main lib soon): https://github.com/pandas-profiling/pandas-profiling/tree/spark-branch
* Overview of [design](https://drive.google.com/file/d/1jyIwE3mGTwWeInV_Gr0T5tpCzheLFh73/view?usp=sharing) (To view, comment)

### Objective 
Enable pandas-profiling to use a spark backend in order to profile spark dataframes

### Progress

* Tracked in [Github Projects](https://github.com/pandas-profiling/pandas-profiling/projects/3)

### General Constraints 
* As much as possible, use spark.sql and native spark dataframe functions. Do not bring data to local - because if we can, we could just use .toPandas() and apply usual profile report.
* Also, we need to assume that we can only perform read operations on the spark dataframe, and not modifying/write functions so as not to inadvertently crash the user's spark server.

### Broad implementation goal 
We will try our best to replace all functions that operate on a pandas dataframe to spark functions operating on spark dataframe, without interfering with the rest of the result flow. This ensures that we can retain as much of the config builder,report builder and visualisation code as possible.

### Implementation Strategy and Outline

1. Configurations (See Configurations) 
We need to properly set spark default configurations and inject it during profile time 

2. Description (see Column Level Profiling)

| Native spark type| Visions type map | Description Functions     | Progress|
|------------------|------------------|---------------------------| -----|
| Header      | Unsupported | describe_counts, describe_generic, describe_supported  ||
| Spark numeric types| Numeric| describe_numeric_1d||
| Paragraph   | DateTime| describe_date_1d      ||
| StringType	| Categorical| describe_categorical_1d||
| Paragraph   | Boolean| And more      ||
| Paragraph   | URL| describe_url_1d||
| Paragraph   | Path| describe_path_1d||
| Paragraph   | File| describe_file_1d      ||
| Paragraph   | Image| describe_image_1d      ||


Numeric types
ByteType: Represents 1-byte signed integer numbers. The range of numbers is from -128 to 127.
ShortType: Represents 2-byte signed integer numbers. The range of numbers is from -32768 to 32767.
IntegerType: Represents 4-byte signed integer numbers. The range of numbers is from -2147483648 to 2147483647.
LongType: Represents 8-byte signed integer numbers. The range of numbers is from -9223372036854775808 to 9223372036854775807.
FloatType: Represents 4-byte single-precision floating point numbers.
DoubleType: Represents 8-byte double-precision floating point numbers.
DecimalType: Represents arbitrary-precision signed decimal numbers. Backed internally by java.math.BigDecimal. A BigDecimal consists of an arbitrary precision integer unscaled value and a 32-bit integer scale.
String type
StringType: Represents character string values.
VarcharType(length): A variant of StringType which has a length limitation. Data writing will fail if the input string exceeds the length limitation. Note: this type can only be used in table schema, not functions/operators.
CharType(length): A variant of VarcharType(length) which is fixed length. Reading column of type CharType(n) always returns string values of length n. Char type column comparison will pad the short one to the longer length.
Binary type
BinaryType: Represents byte sequence values.
Boolean type
BooleanType: Represents boolean values.
Datetime type
TimestampType: Represents values comprising values of fields year, month, day, hour, minute, and second, with the session local time-zone. The timestamp value represents an absolute point in time.
DateType: Represents values comprising values of fields year, month and day, without a time-zone.
Complex types
ArrayType(elementType, containsNull): Represents values comprising a sequence of elements with the type of elementType. containsNull is used to indicate if elements in a ArrayType value can have null values.
MapType(keyType, valueType, valueContainsNull): Represents values comprising a set of key-value pairs. The data type of keys is described by keyType and the data type of values is described by valueType. For a MapType value, keys are not allowed to have null values. valueContainsNull is used to indicate if values of a MapType value can have null values.
StructType(fields): Represents values with the structure described by a sequence of StructFields (fields).
StructField(name, dataType, nullable): Represents a field in a StructType. The name of a field is indicated by name. The data type of a field is indicated by dataType. nullable is used to indicate if values of these fields can have null values.