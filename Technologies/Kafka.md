# Apache Kafka: From Beginner to Expert

## 1. Introduction (Beginner)

### What is Apache Kafka?
Apache Kafka is an open-source distributed event streaming platform used by thousands of companies for high-performance data pipelines, streaming analytics, data integration, and mission-critical applications. Unlike traditional message queues (like RabbitMQ) that delete messages once read, Kafka acts as a distributed commit log, storing streams of records durably and fault-tolerantly.

### Core Concepts
- **Event/Record/Message**: The fundamental unit of data in Kafka. It consists of a key, value, timestamp, and optional metadata headers.
- **Topic**: A category or feed name to which records are published. Topics in Kafka are always multi-subscriber.
- **Producer**: An application that publishes (writes) events to one or more Kafka topics.
- **Consumer**: An application that subscribes to (reads and processes) events from one or more Kafka topics.

## 2. Architecture & Components (Intermediate)

### Partitions and Offsets
Topics are broken down into **partitions**. A partition is an ordered, immutable sequence of records that is continually appended to. 
- **Offset**: Each record within a partition is assigned a sequential ID number called the *offset*, which uniquely identifies each record within the partition.
- **Why partition?**: Partitions allow a topic's data to be distributed across multiple servers, enabling horizontal scalability. It allows multiple consumers to read from a topic in parallel.

### Brokers and Clusters
A Kafka cluster consists of one or more servers called **Brokers**. Each broker stores data and serves client requests. Partitions are distributed across brokers, and Kafka replicates partitions across multiple brokers for fault tolerance (Leader/Follower model).

### Consumer Groups
Consumers label themselves with a **consumer group** name. Each partition in a topic is consumed by exactly one consumer within a consumer group.
- If you have 4 partitions and 4 consumers in a group, each consumer reads from 1 partition.
- If you have 4 partitions and 2 consumers in a group, each consumer reads from 2 partitions.
- This is how Kafka achieves massive parallel processing.

### Zookeeper vs. KRaft
Historically, Kafka relied on Apache ZooKeeper to manage cluster metadata and broker coordination. Newer versions of Kafka (post v2.8) use KRaft (Kafka Raft), an internal consensus protocol that removes the ZooKeeper dependency, simplifying architecture and improving scalability.

## 3. Practical Usage & Examples (Intermediate)

### Running Kafka Locally (Docker Compose)
Here is a simple `docker-compose.yml` to run Kafka (KRaft mode) locally for testing:

```yaml
version: '3'
services:
  kafka:
    image: bitnami/kafka:latest
    ports:
      - "9092:9092"
    environment:
      - KAFKA_ENABLE_KRAFT=yes
      - KAFKA_CFG_PROCESS_ROLES=broker,controller
      - KAFKA_CFG_CONTROLLER_LISTENER_NAMES=CONTROLLER
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://localhost:9092
      - KAFKA_BROKER_ID=1
      - KAFKA_CFG_CONTROLLER_QUORUM_VOTERS=1@127.0.0.1:9093
```

### Python Example using `confluent-kafka`

**Installation:**
```bash
pip install confluent-kafka
```

**Producer (producer.py):**
```python
from confluent_kafka import Producer
import json

conf = {'bootstrap.servers': 'localhost:9092'}
producer = Producer(conf)

def delivery_report(err, msg):
    if err is not None:
        print(f'Message delivery failed: {err}')
    else:
        print(f'Message delivered to {msg.topic()} [{msg.partition()}] at offset {msg.offset()}')

topic = "robot-sensor-data"

for i in range(5):
    data = {"sensor_id": i, "temperature": 20.5 + i}
    # Produce message (key helps ensure messages with same key go to same partition)
    producer.produce(topic, key=str(i), value=json.dumps(data), callback=delivery_report)

# Wait for any outstanding messages to be delivered
producer.flush()
```

**Consumer (consumer.py):**
```python
from confluent_kafka import Consumer, KafkaError

conf = {
    'bootstrap.servers': 'localhost:9092',
    'group.id': 'robot-analytics-group',
    'auto.offset.reset': 'earliest' # Start reading from the beginning if no offset exists
}

consumer = Consumer(conf)
consumer.subscribe(["robot-sensor-data"])

try:
    while True:
        msg = consumer.poll(timeout=1.0) # Poll for new messages
        if msg is None: continue
        
        if msg.error():
            if msg.error().code() == KafkaError._PARTITION_EOF:
                continue # End of partition reached
            else:
                print(msg.error())
                break
                
        print(f"Received message: key={msg.key().decode('utf-8')} value={msg.value().decode('utf-8')}")

except KeyboardInterrupt:
    pass
finally:
    # Close down consumer to commit final offsets.
    consumer.close()
```

## 4. Advanced Concepts & Best Practices (Expert)

### Exactly-Once Semantics (EOS)
Traditionally messaging systems offer "At-least-once" or "At-most-once". Kafka supports EOS, ensuring that even if a producer retries sending a message due to a network error, it will only be written to the Kafka log exactly once. This is critical for financial transactions and accurate counting.

### Log Compaction
Normally, Kafka retains messages for a configured time (e.g., 7 days) or size. With Log Compaction enabled on a topic, Kafka guarantees to retain at least the *last known value* for each message key. This is incredibly useful for restoring state, acting like a distributed database table.

### Key-based Partitioning
If a producer specifies a `key` when sending a message, Kafka hashes the key and uses it to determine the partition. This guarantees that all messages with the same key (e.g., all events for `robot_id=A12`) will always go to the same partition. Since partition order is guaranteed, consumers process events for that specific robot in the exact order they occurred.

### Stream Processing (Kafka Streams / ksqlDB)
Kafka is not just for moving data; it's for processing it in real-time. 
- **Kafka Streams**: A client library for building applications and microservices, where the input and output data are stored in Kafka clusters.
- **ksqlDB**: The event streaming database purpose-built for stream processing applications using SQL syntax (e.g., `CREATE STREAM anomalous_temps AS SELECT * FROM temperatures WHERE temp > 100`).
