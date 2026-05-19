# 🚀 Kafka Setup with Docker & Python Producer-Consumer

This project demonstrates how to set up **Apache Kafka using Docker Compose** in **KRaft Mode** and interact with Kafka topics using Python.

The project includes:

- Kafka setup using Docker
- Kafka container configuration
- Topic creation and validation
- Topic description and partition details
- Viewing real-time events/messages
- Python Kafka dependency installation

---

# 📌 Tech Stack

- Apache Kafka
- Docker
- Docker Compose
- Python
- confluent-kafka

---

# 📂 Project Structure

```bash
Kafka/
│
├── docker-compose.yaml
├── venv/
└── README.md
```

---

# ⚙️ Step 1: Create Virtual Environment

```cmd
python -m venv venv
```

---

# ⚙️ Step 2: Activate Virtual Environment

```cmd
venv\Scripts\activate
```

After activation:

```cmd
(venv) C:\Kafka>
```

---

# ⚙️ Step 3: Install Kafka Python Dependency

Install the `confluent-kafka` library:

```cmd
pip3 install confluent-kafka
```

---

# 🐳 Step 4: Kafka Docker Configuration

Create a `docker-compose.yaml` file.

This configuration runs Kafka in **KRaft Mode** without Zookeeper.

```yaml
services:
  kafka:
    image: confluentinc/cp-kafka:7.8.3
    container_name: kafka

    ports:
      - "9092:9092"

    environment:
      KAFKA_KRAFT_MODE: "true"

      CLUSTER_ID: "q1Sh-9_ISia_zwGINzRvyQ"

      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller

      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093

      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1

      KAFKA_LISTENERS: PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093

      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092

      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER

      KAFKA_LOG_DIRS: /tmp/kraft-combined-logs

    volumes:
      - kafka_kraft:/var/lib/kafka/data

volumes:
  kafka_kraft:
```

---

# 🚀 Step 5: Start Kafka Container

Run the following command:

```cmd
docker compose up -d
```

To verify the container is running:

```cmd
docker ps
```

---

# 📌 Step 6: Validate Kafka Topics

Validate that the topic was created in Kafka container:

```cmd
docker exec -it kafka kafka-topics --list --bootstrap-server localhost:9092
```

---

# 📌 Step 7: Describe Kafka Topic

Describe the topic and view partition details:

```cmd
docker exec -it kafka kafka-topics --bootstrap-server localhost:9092 --describe --topic new_orders
```

This command shows:

- Topic name
- Partition count
- Replication factor
- Leader broker
- ISR details

---

# 📌 Step 8: View All Events in Topic

Consume all events/messages from the beginning:

```cmd
docker exec -it kafka kafka-console-consumer --bootstrap-server localhost:9092 --topic orders --from-beginning
```

This helps monitor all Kafka events in real time.

---

# 📌 Kafka Concepts Covered

✅ Kafka Broker  
✅ KRaft Mode  
✅ Kafka Topics  
✅ Partitions  
✅ Event Streaming  
✅ Producer & Consumer Basics  
✅ Dockerized Kafka Setup

---

# 🎯 Learning Outcome

Through this project, I learned:

- How Apache Kafka works
- Running Kafka without Zookeeper using KRaft
- Dockerizing Kafka infrastructure
- Kafka topic management
- Real-time event streaming
- Using Kafka with Python applications

---

# 🔥 Future Improvements

- Add Kafka Producer using Python
- Add Kafka Consumer using Python
- Integrate with FastAPI
- Add Real-time Data Streaming
- Build End-to-End Event-Driven Pipeline

---

# 👨‍💻 Author

Kalyanam Chakrawarty
