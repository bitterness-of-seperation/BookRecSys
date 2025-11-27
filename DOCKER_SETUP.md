# Docker Setup Guide for Book Recommendation System

## Services Overview

This Docker Compose setup includes all required services for the Book Recommendation System:

| Service | Port | Purpose |
|---------|------|---------|
| MongoDB | 27017 | Main database for books, ratings, and recommendations |
| Redis | 6379 | Cache for user behavior |
| Elasticsearch | 9200, 9300 | Full-text search engine |
| Kafka | 9092 | Message queue for real-time recommendations |
| Zookeeper | 2181 | Kafka coordination service |

## Prerequisites

- Docker Desktop installed and running
- At least 4GB RAM available for Docker
- Ports 27017, 6379, 9200, 9300, 9092, 2181 available

## Quick Start

### 1. Start All Services

```bash
# Navigate to project root
cd D:\wmy\First_Semester_Junior\xuekeshijian_3\BookRecSys-master

# Start all services in background
docker-compose up -d

# View logs
docker-compose logs -f

# Check service status
docker-compose ps
```

### 2. Verify Services

**MongoDB:**
```bash
# Connect to MongoDB
docker exec -it book-mongodb mongo

# In mongo shell
use recommender
show collections
```

**Redis:**
```bash
# Test Redis
docker exec -it book-redis redis-cli ping
# Should return: PONG
```

**Elasticsearch:**
```bash
# Check Elasticsearch health
curl http://localhost:9200/_cluster/health
```

**Kafka:**
```bash
# List Kafka topics
docker exec -it book-kafka kafka-topics --list --bootstrap-server localhost:9092

# Create required topics (if not auto-created)
docker exec -it book-kafka kafka-topics --create --topic log --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1
docker exec -it book-kafka kafka-topics --create --topic recommender --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1
```

## Managing Services

### Start Services
```bash
docker-compose up -d
```

### Stop Services
```bash
docker-compose down
```

### Stop and Remove All Data
```bash
docker-compose down -v
```

### Restart a Specific Service
```bash
docker-compose restart mongodb
docker-compose restart redis
docker-compose restart kafka
```

### View Logs
```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f mongodb
docker-compose logs -f kafka
```

## Service Details

### MongoDB
- **Image**: mongo:4.4
- **Database**: recommender
- **Data persistence**: mongodb_data volume
- **Connection string**: `mongodb://localhost:27017/recommender`

### Redis
- **Image**: redis:6.2-alpine
- **Persistence**: AOF enabled
- **Data persistence**: redis_data volume
- **Connection**: `localhost:6379`

### Elasticsearch
- **Image**: elasticsearch:6.8.23
- **Cluster name**: book-elasticsearch
- **Memory**: 512MB heap size
- **Ports**: 9200 (HTTP), 9300 (Transport)
- **Data persistence**: elasticsearch_data volume

### Kafka
- **Image**: confluentinc/cp-kafka:7.0.1
- **Broker**: localhost:9092
- **Auto-create topics**: Enabled
- **Data persistence**: kafka_data volume
- **Topics**: log, recommender

### Zookeeper
- **Image**: confluentinc/cp-zookeeper:7.0.1
- **Port**: 2181
- **Data persistence**: zookeeper_data and zookeeper_logs volumes

## Configuration Changes

All application configuration files have been updated to use `localhost` instead of `192.168.2.88`:

### Updated Files:
1. `book-server/src/main/resources/application.yml`
2. `book-recommender/Dataloader/src/main/scala/com/wan/recommender/Dataloader.scala`
3. `book-recommender/StatisticsRecommender/src/main/scala/com/wan/statistics/StatisticsRecommender.scala`
4. `book-recommender/OfflineRecommender/src/main/scala/com/wan/offline/OfflineRecommender.scala`
5. `book-recommender/OnlineRecommender/src/main/scala/com/wan/online/OnlineRecommender.scala`
6. `book-recommender/KafkaStreaming/src/main/java/com/wan/kafkastreaming/Application.java`

## Troubleshooting

### MongoDB Connection Issues
```bash
# Check if MongoDB is running
docker ps | grep mongodb

# View MongoDB logs
docker-compose logs mongodb

# Restart MongoDB
docker-compose restart mongodb
```

### Elasticsearch Won't Start
```bash
# Increase vm.max_map_count (Linux/WSL2)
# On Windows with WSL2:
wsl -d docker-desktop
sysctl -w vm.max_map_count=262144
exit

# Then restart
docker-compose restart elasticsearch
```

### Kafka Connection Issues
```bash
# Make sure Zookeeper is running first
docker-compose ps zookeeper

# Check Kafka logs
docker-compose logs kafka

# Restart both services
docker-compose restart zookeeper
docker-compose restart kafka
```

### Port Already in Use
```bash
# Find what's using the port (Windows)
netstat -ano | findstr :27017

# Stop the conflicting service or change Docker port mapping in docker-compose.yml
```

### Clear All Data and Start Fresh
```bash
# Stop and remove everything including volumes
docker-compose down -v

# Remove all images (optional)
docker-compose down --rmi all -v

# Start again
docker-compose up -d
```

## Data Persistence

All data is persisted in Docker volumes:
- `mongodb_data` - MongoDB database files
- `redis_data` - Redis data
- `elasticsearch_data` - Elasticsearch indices
- `kafka_data` - Kafka topics and messages
- `zookeeper_data` - Zookeeper data
- `zookeeper_logs` - Zookeeper logs

**To backup data:**
```bash
# List volumes
docker volume ls

# Backup MongoDB
docker run --rm -v mongodb_data:/data -v D:/backup:/backup mongo:4.4 tar czf /backup/mongodb_backup.tar.gz /data

# Restore MongoDB
docker run --rm -v mongodb_data:/data -v D:/backup:/backup mongo:4.4 tar xzf /backup/mongodb_backup.tar.gz -C /
```

## Next Steps

After all services are running:

1. **Compile the project**:
   ```bash
   cd book-recommender
   mvn clean compile
   ```

2. **Run data loader**:
   ```bash
   cd Dataloader
   # Update CSV file paths in Dataloader.scala first
   # Then run the main class
   ```

3. **Run recommender modules** (in order):
   - StatisticsRecommender
   - OfflineRecommender
   - (Optional) KafkaStreaming
   - (Optional) OnlineRecommender

4. **Start the server**:
   ```bash
   cd book-server
   mvn spring-boot:run
   ```

5. **Access the API**:
   - http://localhost:9090

## Resource Requirements

**Minimum:**
- CPU: 2 cores
- RAM: 4GB
- Disk: 10GB

**Recommended:**
- CPU: 4 cores
- RAM: 8GB
- Disk: 20GB

## Network

All services run on a custom Docker network `book-network` for isolated communication.

Services can communicate with each other using container names:
- `mongodb:27017`
- `redis:6379`
- `kafka:9092`
- `zookeeper:2181`

But from the host (your Java/Scala applications), use `localhost` with the mapped ports.
