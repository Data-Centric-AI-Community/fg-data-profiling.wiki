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

### Strategy


### Implementations

Description 
            "Unsupported": [
                describe_counts,
                describe_generic,
                describe_supported,
            ],
            "Numeric": [
                describe_numeric_1d,
            ],
            "DateTime": [
                describe_date_1d,
            ],
            "Categorical": [
                describe_categorical_1d,
            ],
            "Boolean": [],
            "URL": [
                describe_url_1d,
            ],
            "Path": [
                describe_path_1d,
            ],
            "File": [
                describe_file_1d,
            ],
            "Image": [
                describe_image_1d,
            ]



###
Design 

![Design Specs](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=pandas_profiling_architecture_describe#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1jyIwE3mGTwWeInV_Gr0T5tpCzheLFh73%26export%3Ddownload)