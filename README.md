# Local Grafana & Prometheus Setup

This setup provides a local monitoring stack for your Spring Boot application.

## Prerequisites

- Docker and Docker Compose installed
- Spring Boot application with Prometheus actuator endpoint exposed at `/actuator/prometheus`

## Spring Boot Configuration

Add these dependencies to your `pom.xml`:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

Add to `application.yml` or `application.properties`:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: prometheus,health,info,metrics
  metrics:
    export:
      prometheus:
        enabled: true
```

## Usage

1. Start the monitoring stack:
   ```bash
   docker-compose up -d
   ```

2. Start your Spring Boot application on port 8080

3. Access the services:
   - **Grafana**: http://localhost:3000 (admin/admin)
   - **Prometheus**: http://localhost:9090

4. Stop the stack:
   ```bash
   docker-compose down
   ```

## Configuration

- **Prometheus config**: `prometheus/prometheus.yml`
  - Default Spring Boot app target: `host.docker.internal:8080/actuator/prometheus`
  - Modify the target if your app runs on a different port

- **Grafana datasource**: Auto-provisioned via `grafana/provisioning/datasources/datasource.yml`

## Grafana Dashboards

Recommended dashboards (import by ID in Grafana):
- **JVM (Micrometer)**: 4701
- **Spring Boot Statistics**: 6756
- **Spring Boot APM Dashboard**: 12900

To import: Grafana UI → Dashboards → Import → Enter dashboard ID
