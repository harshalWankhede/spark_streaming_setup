# spark_streaming_setup
this repo has docker setup to run kafka and jupyter notebook. The notebook covers basics of spark streaming

The docker-compose.yml
Create a folder, say ~/spark-streaming-lab/, and put this file in it.



cd ~/spark-streaming-lab
docker-compose up -d


# Create a topic
docker exec -it kafka kafka-topics --create \
  --topic user-events2 \
  --bootstrap-server localhost:9092 \
  --partitions 1 \
  --replication-factor 1

# List topics
docker exec -it kafka kafka-topics --list \
  --bootstrap-server localhost:9092

# Produce messages
docker exec -it kafka kafka-console-producer \
  --topic user-events \
  --bootstrap-server localhost:9092

# Consume messages
docker exec -it kafka kafka-console-consumer \
  --topic user-events \
  --bootstrap-server localhost:9092 \
  --from-beginning
