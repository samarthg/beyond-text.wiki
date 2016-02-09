
Command to execute ParquetToCsv job. Please make sure in build.gradle main class name is refering to ParquetToCsv class.

/usr/local/hadoop/bin/hadoop jar /home/nikita/Documents/file_format_testings/beyond-text/build/libs/beyond-text-all.jar gzip hdfs:///parquettocsv/part-m-00000.gz.parquet file:////home/nikita/Documents/output_3

Command to execute ParquetToParquet job. Please make sure in build.gradle main class name is refering to ParquetToParquet class.

 /usr/local/hadoop/bin/hadoop jar /home/nikita/Documents/file_format_testings/beyond-text/build/libs/beyond-text-all.jar gzip hdfs:///parquettocsv/part-m-00000.gz.parquet file:////home/nikita/Documents/output_3

Command to execute AvroToParquet job. Please make sure in build.gradle main class name is refering to AvroToParquet class.

/usr/local/hadoop/bin/hadoop jar /home/nikita/Documents/file_format_testings/beyond-text/build/libs/beyond-text-all.jar hdfs:///avrotoparquet/twitter.avsc file:////home/nikita/Documents/file_format_testings/beyond-text/src/main/resources/twitter.avro file:////home/nikita/Documents/output_10
