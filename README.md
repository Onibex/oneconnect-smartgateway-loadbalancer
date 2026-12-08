# Onibex OneConnect — Load Balancer

Netflix Eureka service registry and Spring Cloud Gateway (service-discovery / load-balanced topology). Part of the **Onibex OneConnect** platform.

> **Two gateway topologies.** This repository is the **service-discovery** gateway: a Spring Cloud Gateway that resolves routes dynamically through the bundled Netflix **Eureka** registry (load-balanced topology). For the standalone gateway with edge authentication and static routes, see [`oneconnect-smartgateway-api-gateway`](https://github.com/Onibex/oneconnect-smartgateway-api-gateway).

## Role

Netflix Eureka service registry and Spring Cloud Gateway for the Onibex OneConnect platform.

## Build

```bash
./mvnw -q clean package -DskipTests
java -jar target/*.jar
```

Or build a container image:

```bash
docker build -t oneconnect-loadbalancer .
```

## Deployment

Designed to run on **Kubernetes** as part of the OneConnect platform. See the documentation hub (below) for the Helm charts / manifests and configuration.

## Tech stack

- Java
- Spring Boot
- Spring Cloud Gateway
- Netflix Eureka

## Documentation

See the OneConnect documentation hub: https://github.com/onibex/oneconnect-docs

## License

Source-available under [LICENSE.md](LICENSE.md) — dual **PolyForm Strict 1.0.0 / PolyForm Free Trial 1.0.0**. Read, study and evaluate freely; **commercial or production use requires a commercial license** (see [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md) · `contact@onibex.com`). Third-party dependencies keep their own licenses — see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

© 2026 Onibex, LLC — https://onibex.com
