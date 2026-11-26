# kafka-shop-inventory-service

Stock levels and selling prices per product.

Part of **Kafka Shop**, a small e-commerce system made of Spring Boot microservices that talk over HTTP and
Kafka. To run the whole shop with Kafka, the databases and the observability stack, see
[kafka-shop-platform](https://github.com/lukaszmrowka-prog/kafka-shop-platform).

| | |
|---|---|
| Port | 8084 |
| Data store | MySQL |
| Calls over HTTP | none |
| Consumes from Kafka | none |
| Publishes to Kafka | `inventoryChangedTopic` |

## Build and run

```bash
mvn -DskipTests package            # Java 17
docker build -t kafka-shop/inventory-service .
```

Spring Boot 3.1.4, Spring Cloud 2022.0.4. The image includes the OpenTelemetry Java agent; it is enabled
with `JAVA_TOOL_OPTIONS=-javaagent:/otel/opentelemetry-javaagent.jar`.

## Origin

Split out of [Kharzixen/Microservices-Project-With-Kafka](https://github.com/Kharzixen/Microservices-Project-With-Kafka) (module
`Microservices-parent/inventory-service`), with that module's git history.
