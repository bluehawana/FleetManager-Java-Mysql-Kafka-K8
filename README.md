# Fleet Manager (Java, MySQL, Kafka)

A Spring Boot backend for a small vehicle fleet. It stores vehicles and their status reports (position, speed, fuel level, engine status) in MySQL, and publishes every status update to a Kafka topic so other services can react to it.

This is an early backend prototype: there is no frontend, Dockerfile or Kubernetes manifest in this repository yet.

## Features

- REST API for creating, reading, updating and deleting vehicles
- Status updates per vehicle, keyed by VIN, stored in MySQL
- Each status update is published to the Kafka topic `vehicle-status-updates` (keyed by VIN) and read back by a consumer in the same app
- Schema and sample data (Scania, MAN and Volvo trucks and buses) loaded on startup from `schema.sql` and `data.sql`

## Tech stack

- Java 21, Spring Boot 3.2 (Web, Data JPA)
- Spring for Apache Kafka
- MySQL (`mysql-connector-j`)
- Lombok, Maven

## How it works

```mermaid
flowchart LR
    C[Client] -->|POST status update| API[Spring Boot API]
    API -->|save| DB[(MySQL)]
    API -->|publish| K[[Kafka: vehicle-status-updates]]
    K --> CON[KafkaConsumerService]
```

## API

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/vehicles` | List vehicles |
| GET | `/api/vehicles/{id}` | Get one vehicle |
| POST | `/api/vehicles` | Create a vehicle |
| PUT | `/api/vehicles/{id}` | Update a vehicle |
| DELETE | `/api/vehicles/{id}` | Delete a vehicle |
| POST | `/api/vehicles/{vin}/status` | Record a status update and publish it to Kafka |
| GET | `/api/vehicle-statuses` | List all status records |
| GET | `/api/vehicle-statuses/{id}` | Get one status record |
| GET | `/api/vehicle-statuses/vehicle/{vehicleId}` | Status history for a vehicle |
| POST | `/api/vehicle-statuses` | Create a status record |
| DELETE | `/api/vehicle-statuses/{id}` | Delete a status record |

Example status update body:

```json
{ "latitude": 57.70, "longitude": 11.97, "speed": 62.5, "fuelLevel": 0.71, "engineStatus": "RUNNING" }
```

## Running locally

Requirements: JDK 21, Maven, a MySQL 8 server and a Kafka broker on `localhost`.

`application.properties` is gitignored, so create `src/main/resources/application.properties` with at least:

```properties
server.port=8088
spring.datasource.url=jdbc:mysql://localhost:3306/fleetmanager?createDatabaseIfNotExist=true
spring.datasource.username=<db-user>
spring.datasource.password=<db-password>
spring.jpa.hibernate.ddl-auto=update
spring.jpa.defer-datasource-initialization=true
spring.sql.init.mode=always
spring.kafka.bootstrap-servers=localhost:9092
```

Kafka also needs JSON serializer/deserializer settings for `VehicleStatusEvent` (`spring.kafka.producer.value-serializer`, `spring.kafka.consumer.value-deserializer` and trusted packages).

Then:

```bash
mvn spring-boot:run
```

## Status and known limitations

- Prototype from mid-2024; no tests.
- The consumer only logs received events.
- `Vehicle.getVehicleStatuses()` calls itself and needs a proper `@OneToMany` mapping before the `VehicleStatus`-based update path can work.
- Column types differ between `schema.sql` and the JPA entities (`year`, `timestamp`).
- An earlier version of this README described a React frontend and Docker/Kubernetes/Heroku deployment; none of that is in this repository.

## License

MIT.
