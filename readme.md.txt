# Hadoop WordCount MapReduce on Windows (Pseudo-Distributed Mode)

## Objective
Run the classic WordCount program using Hadoop MapReduce on a pseudo-distributed Hadoop cluster configured on Windows.  
The input file is stored in HDFS, processed using mapper and reducer tasks, and the final word counts are read from HDFS.

## Environment
- OS: Windows 10
- Hadoop: 3.3.6
- Java: JDK 11
- Mode: Pseudo-distributed (single-node cluster)
- HDFS + YARN enabled

## Key Configuration Files
- `core-site.xml`
- `hdfs-site.xml`
- `mapred-site.xml`
- `yarn-site.xml`

These files configure:
- Default filesystem (`hdfs://localhost:9000`)
- HDFS NameNode and DataNode directories
- MapReduce to run on YARN
- YARN NodeManager shuffle service

## Steps to Run

1). **Start Hadoop daemons:**
   ```bash
   start-dfs.cmd
   start-yarn.cmd

2)Verify daemons:

jps

Expected:

NameNode
DataNode
ResourceManager
NodeManager

3)Upload input to HDFS:

hdfs dfs -rm -r /input /output
hdfs dfs -mkdir /input
hdfs dfs -put C:/sample1.txt /input
hdfs dfs -ls /input

4)Run WordCount Job

hadoop jar %HADOOP_HOME%/share/hadoop/mapreduce/hadoop-mapreduce-examples-3.3.6.jar wordcount /input /output

5)View Output

hdfs dfs -cat /output/part-r-00000

