# yugo-eureka

Service registry for the Yugo microservices, built on Netflix Eureka.

![Java 21](https://img.shields.io/badge/Java-21-orange)
![Spring Boot 4.0.6](https://img.shields.io/badge/Spring_Boot-4.0.6-6DB33F?logo=springboot&logoColor=white)
![Eureka](https://img.shields.io/badge/Netflix_Eureka-server-blue)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[Yugo overview](https://github.com/yugo-org) · [Architecture](https://github.com/yugo-org#architecture) · [Run the platform](https://github.com/yugo-org/yugo-infra)

## What it does

Yugo services register here, and [yugo-gateway](https://github.com/yugo-org/yugo-gateway) looks them up by name to route requests. The registry is protected with HTTP basic auth; only `/actuator/health` is public.

```mermaid
flowchart LR
    S[Yugo services] -->|register, heartbeat| E[yugo-eureka :8761]
    G[yugo-gateway] -->|lookup| E
```

## Tech stack

Java 21, Spring Boot 4.0.6, Spring Cloud 2025.1.1 (Eureka Server), Spring Security.

## Getting started

Prerequisite: JDK 21.

| Variable | Description |
|---|---|
| `EUREKA_USER` | Basic-auth user |
| `EUREKA_PASSWORD` | Basic-auth password. Always set it, and give clients the same value |
| `EUREKA_HOST` | Instance hostname, used by the `prod` profile |

```bash
./mvnw spring-boot:run
```

The dashboard is at http://localhost:8761.

Docker (run from the directory that contains both `yugo-commons` and `yugo-eureka`):

```bash
docker build -f yugo-eureka/Dockerfile -t yugo-eureka .
```

The image exposes port 8761.

## Part of Yugo

Yugo is a smart public transit platform for Kathmandu: NFC/QR fare payment and live bus tracking. See all repositories at https://github.com/yugo-org.

## License

[MIT](LICENSE)
