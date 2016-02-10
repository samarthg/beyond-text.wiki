Command to Execute TextToAvro jar is as below:-

/usr/local/hadoop/bin/hadoop jar beyond-text-all.jar hdfs:///test.csv file:///home/nikita/Desktop/outp_2 .

test.csv can be any csv file with headers.



Command to Execute TextToAvro_2 jar is as below:-

This jar should be referred for further processing. 

/usr/local/hadoop/bin/hadoop jar beyond-text-all.jar hdfs:///twitter.avsc hdfs:///test_converted13.csv file:///home/nikita/Desktop/outp_4

twitter.avsc:- Schema file.
test_converted13.csv :- Csv file.


Command to Execute AvroToText jar is as below:-

/usr/local/hadoop/bin/hadoop jar beyond-text-all.jar hdfs:///twitter.avsc file:///home/nikita/Desktop/outp_4/part* file:///home/edureka/Desktop/op_41
