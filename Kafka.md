## Codes:
* first part:  
  https://www.conduktor.io/apache-kafka-for-beginners

* 2nd part:  
  https://github.com/conduktor/kafka-beginners-course

## Kafka Cli
### Topics:  
* list topics  
  kafka-topics.sh --bootstrap-server localhost:9092 --list 
* Create a topic (working)  
  kafka-topics.sh --bootstrap-server localhost:9092 --topic first_topic --create --partitions 3 --replication-factor 1

* Describe a topic  
  kafka-topics.sh --bootstrap-server localhost:9092 --topic first_topic --describe

* Delete a Topic  
  kafka-topics.sh --bootstrap-server localhost:9092 --topic first_topic --delete
  (only works if delete.topic.enable=true)

### Producer:  
* Open producer console  
  kafka-console-producer.sh --bootstrap-server localhost:9092 --topic first_topic 

* producing with properties  
  kafka-console-producer.sh --bootstrap-server localhost:9092 --topic first_topic --producer-property acks=all  

* produce with keys  
  kafka-console-producer --bootstrap-server localhost:9092 --topic first_topic --property parse.key=true --property key.separator=:

