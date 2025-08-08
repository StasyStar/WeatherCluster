FROM jupyter/datascience-notebook:latest

USER root

# Установка зависимостей для работы с HDFS и PostgreSQL
RUN pip install psycopg2-binary pyarrow hdfs requests pandas

# Установка Java для работы с HDFS
RUN apt-get update && \
    apt-get install -y openjdk-8-jdk && \
    apt-get clean

USER jovyan

WORKDIR /home/jovyan/work