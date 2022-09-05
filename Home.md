## Development Guide

### Getting Started on spark development (spark-branch!)

1. Installing system requirements (spark, java, anaconda)

Mac

- Use this guide to install java, spark and anaconda on a m1 mac  [https://mungingdata.com/pyspark/install-delta-lake-jupyter-conda-mac/](https://mungingdata.com/pyspark/install-delta-lake-jupyter-conda-mac/)

Linux or Windows with WSL

```bash
export SPARK_VERSION=3.2.0
export SPARK_DIRECTORY=/opt/spark
export HADOOP_VERSION=2.7

mkdir -p ${SPARK_DIRECTORY}
sudo apt-get update
sudo apt-get -y install openjdk-8-jdk
curl https://archive.apache.org/dist/spark/spark-${SPARK_VERSION}/spark-${SPARK_VERSION}-bin-hadoop${HADOOP_VERSION}.tgz \
--output ${SPARK_DIRECTORY}/spark.tgz
cd ${SPARK_DIRECTORY} && tar -xvzf spark.tgz && mv spark-${SPARK_VERSION}-bin-hadoop${HADOOP_VERSION} spark
```

2. Installing python library requirements in a conda env. Pull [[spark-branch](https://github.com/ydataai/pandas-profiling/tree/spark-branch)](https://github.com/ydataai/pandas-profiling/tree/spark-branch) and run

```bash
conda env create -f venv/spark.yml
```

This creates your conda env for spark called spark-env with all requirements packed inside

then activate the environment using

```bash
source activate spark-env
```

3. Finally, run the command which should execute and provide profiling for some spark data

```bash
tests/backends/spark_backend/example.py
```

Don’t worry about any errors you see for now - as long as the report builds properly.

![image](https://user-images.githubusercontent.com/17007874/188490035-2ce8243a-072b-48de-8a12-b6e0139faa5a.png)

![image](https://user-images.githubusercontent.com/17007874/188490024-67976ba5-6f44-4b36-a2fa-37fb1386ba58.png)
