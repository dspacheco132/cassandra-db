# Cassandra DB - Docker

Docker setup to run Apache Cassandra.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

## Usage

### Start Cassandra

```bash
docker compose up -d
```

Cassandra takes about 30–60 seconds to become ready. Port **9042** is used for CQL (Cassandra Query Language) connections.

### Check if it's running

```bash
docker compose ps
docker compose logs -f cassandra
```

### Connect via cqlsh (inside the container)

```bash
docker compose exec cassandra cqlsh
```

### Stop

```bash
docker compose down
```

### Stop and remove data

```bash
docker compose down -v
```

## Connection

- **Host:** `localhost`
- **Port:** `9042`
- **Protocol:** CQL (binary)

Example connection string for applications: `localhost:9042`

## Data

Data is persisted in the `cassandra_data` volume. Even after stopping the containers, data is kept until you run `docker compose down -v`.
