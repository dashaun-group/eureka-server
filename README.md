# eureka-server

[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/dashaun-group/eureka-server/badge)](https://scorecard.dev/viewer/?uri=github.com/dashaun-group/eureka-server) [![CodeQL](https://github.com/dashaun-group/eureka-server/actions/workflows/codeql.yml/badge.svg)](https://github.com/dashaun-group/eureka-server/actions/workflows/codeql.yml) [![Known Vulnerabilities](https://snyk.io/test/github/dashaun-group/eureka-server/badge.svg)](https://snyk.io/test/github/dashaun-group/eureka-server) [![Security Policy](https://img.shields.io/badge/Security-Policy-blue?logo=github)](https://github.com/dashaun-group/eureka-server/security/policy)
![Java 8](https://img.shields.io/badge/Java-8-b07219?logo=openjdk&logoColor=white) ![Spring Boot 2.7.0](https://img.shields.io/badge/Spring%20Boot-2.7.0-6db33f?logo=springboot&logoColor=white) ![Spring Cloud 2021.0.3](https://img.shields.io/badge/Spring%20Cloud-2021.0.3-6db33f?logo=spring&logoColor=white)

**The service registry for the dashaun-group insurance platform.** A Spring Cloud Netflix Eureka server: every domain service and the gateway register here on startup, and the gateway resolves its `lb://` routes against it.

> Part of **[dashaun-group](https://github.com/dashaun-group)**, a Spring Cloud microservices platform on Java 8 and Spring Boot 2.7, built as the baseline for live [Spring Application Advisor](https://enterprise.spring.io/spring-application-advisor) upgrade demos.
>
> [api-gateway](https://github.com/dashaun-group/api-gateway) · **eureka-server** · [customer-service](https://github.com/dashaun-group/customer-service) · [quote-service](https://github.com/dashaun-group/quote-service) · [underwriting-service](https://github.com/dashaun-group/underwriting-service) · [policy-service](https://github.com/dashaun-group/policy-service) · [payment-service](https://github.com/dashaun-group/payment-service) · [claims-service](https://github.com/dashaun-group/claims-service)

## Where it fits

```mermaid
flowchart LR
    gw["api-gateway"]
    eureka[("<b>eureka-server</b><br/>service registry")]
    svcs["customer · quote · underwriting<br/>policy · payment · claims"]

    gw -.->|"discover lb:// targets"| eureka
    gw -.->|register| eureka
    svcs -.->|"register on startup"| eureka
    gw -->|routes| svcs

    classDef me fill:#14361f,stroke:#6db33f,color:#ecfdf5,stroke-width:3px
    classDef other fill:#111827,stroke:#4b5563,color:#e5e7eb
    class eureka me
    class gw,svcs other
```

Nothing in the platform is wired together by hostname. Each client knows only the registry URL, and the registry knows where every instance is running. Because of that, a service can be upgraded, pushed again, and picked up by the gateway with no configuration change anywhere else.

## What it exposes

There are no business endpoints and no controllers in this application.

| Path | Purpose |
| :--- | :--- |
| `/` | The Eureka dashboard, listing every registered instance |
| `/eureka/**` | The Eureka REST API used by clients to register and discover |
| `/actuator/health` | Health check used by Cloud Foundry |
| `/actuator/info` | Running Spring Boot version, Java runtime, start time, and uptime |

The dashboard is a useful second screen during a demo: push a new version of a service and the registry shows the fresh instance alongside the [gateway dashboard](https://github.com/dashaun-group/api-gateway#the-live-dashboard).

The server runs standalone. It does not register with itself or fetch a registry (`eureka.client.register-with-eureka=false`, `eureka.client.fetch-registry=false`).

## Configuration

| Property | Environment variable | Default | Purpose |
| :--- | :--- | :--- | :--- |
| `server.port` | `PORT` | `8080` | HTTP port; Cloud Foundry sets `PORT` |
| `demo.timezone` | | `America/Chicago` | Time zone for the start time in `/actuator/info` |

## Built with

- Spring Boot 2.7.0 on Java 8
- Spring Cloud Netflix Eureka server (Spring Cloud 2021.0.3)
- Spring Boot Actuator with custom `InfoContributor` beans for Spring Boot version, Java runtime, and startup time

## Run locally

Start the registry first, on port 8090, so the gateway can keep 8080:

```bash
PORT=8090 ./mvnw spring-boot:run
```

Open <http://localhost:8090>. Every other application takes `EUREKA_URL=http://localhost:8090/eureka`. The [organization overview](https://github.com/dashaun-group#run-it-locally) has the full start order.

## Deploy to Cloud Foundry

```bash
./mvnw package && cf push
```

Push this application first. [`manifest.yml`](manifest.yml) gives it the internal-only route `eureka-server.apps.internal`, so nothing here is exposed publicly. Every client needs a network policy to reach it:

```bash
for app in api-gateway customer-service quote-service underwriting-service policy-service claims-service payment-service; do
  cf add-network-policy "$app" eureka-server --port 8080 --protocol tcp
done
```

## In the upgrade demo

The registry moves through the same Spring Boot, Spring Cloud, and Java upgrade as its clients. Upgrading it with [Spring Application Advisor](https://enterprise.spring.io/spring-application-advisor) while older clients stay registered shows that the platform can be modernized one application at a time. The [organization overview](https://github.com/dashaun-group#the-upgrade-demo) walks through the full flow.

## Security

See [SECURITY.md](SECURITY.md) to report a vulnerability privately. CodeQL and OpenSSF Scorecard run on every push to `main`.

---

<sub>Built and maintained by [DaShaun Carter](https://dashaun.com), Spring Developer Advocate at Broadcom. More talks, workshops, and demos at [dashaun.com](https://dashaun.com). The company, people, and data in this platform are fictional.</sub>
