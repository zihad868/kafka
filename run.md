
1. Kafka Run with docker: 
docker run -p 9092:9092 apache/kafka


2. another terminal run
docker exec -it acec4849f552 sh


3. go to the 
/opt/kafka/bin


4. then connect kafka topic: 
./kafka-topics.sh --describe --topic quickstart-events --bootstrap-server localhost:9092


  connect Producer:
  ./kafka-console-producer.sh --topic quickstart-events --bootstrap-server localhost:9092


  connect Consumer:
  ./kafka-console-consumer.sh --topic quickstart-events --from-beginning --bootstrap-server localhost:9092

