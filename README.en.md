<h1 align="center">MyShortLink</h1>

<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

## Project Overview
MyShortLink is a distributed URL shortening platform based on **Spring Boot 3** and **Spring Cloud**, offering short-link generation, redirection, analytics, group management, and a recycle bin. It uses a microservices architecture with **Nacos** for service discovery and configuration, **Sentinel** for traffic protection, **RocketMQ** for asynchronous analytics, **Redis** for caching and distributed locks, and **ShardingSphere** for database sharding. **MyBatis-Plus**, **Lombok**, **Knife4j**, and other libraries improve development efficiency.

## Project Structure
- **admin** module `[\`admin\`]`([`admin/pom.xml`](admin/pom.xml:1))
  - Entry point: [`ShortLinkAdminApplication`](admin/src/main/java/org/yilena/myShortLink/admin/ShortLinkAdminApplication.java:1)
  - Responsibilities: administration APIs, users, groups, short-link management, and more
  - Configuration: [`admin/src/main/resources/application.yaml`](admin/src/main/resources/application.yaml:1)

- **gateway** module `[\`gateway\`]`([`gateway/pom.xml`](gateway/pom.xml:1))
  - Entry point: [`GatewayServiceApplication`](gateway/src/main/java/org/yilena/myShortLink/gateway/GatewayServiceApplication.java:1)
  - Responsibilities: unified entry point, routing and forwarding, rate limiting

- **project** module `[\`project\`]`([`project/pom.xml`](project/pom.xml:1))
  - Entry point: [`ShortLinkApplication`](project/src/main/java/org/yilena/myShortLink/project/ShortLinkApplication.java:1)
  - Business implementation: [`ShortLinkServiceImpl`](project/src/main/java/org/yilena/myShortLink/project/service/impl/ShortLinkServiceImpl.java:1) (implements the `ShortLinkService` interface)
  - Configuration: [`project/src/main/resources/application.yaml`](project/src/main/resources/application.yaml:1)
  - Key controller: [`ShortLinkController`](project/src/main/java/org/yilena/myShortLink/project/controller/ShortLinkController.java:1)

- **aggregation** module `[\`aggregation\`]`([`aggregation/pom.xml`](aggregation/pom.xml:1))
  - Aggregates shared dependencies and build configuration for submodules (currently an empty placeholder).

## Technology Stack
- **Language/platform**: Java 21, Spring Boot 3.0.7
- **Microservices**: Spring Cloud Alibaba (Nacos, Sentinel, OpenFeign)
- **Database**: MySQL + ShardingSphere-JDBC (database and table sharding)
- **Cache/locks**: Redis + Redisson
- **Message queue**: RocketMQ
- **ORM**: MyBatis-Plus
- **Libraries**: Lombok, Hutool, Knife4j (Swagger), FastJSON, EasyExcel
- **Build**: Maven multi-module (the root `pom.xml` declares four submodules)

## Quick Start
### 1. Environment Setup
| Component | Version | Notes |
|------|------|------|
| JDK | 21 | Required |
| Maven | 3.9+ | Required |
| MySQL | 8.x | Persistent short-link data |
| Redis | 6.x+ | Cache and distributed locks |
| Nacos | 2.x | Service registry and configuration center |
| RocketMQ | 5.x | Asynchronous analytics |

Ensure all services are running and configure their addresses in `application.yaml` (for example, `spring.datasource.url`, `spring.redis.host`, `spring.cloud.nacos.discovery.server-addr`).

### 2. Build the Project
```bash
# Clone the repository (already available locally in this example)
cd F:/YilenaCode/MyShortLink
# Compile and package all modules
mvn clean install -DskipTests
```
The executable JARs are placed in each module's `target` directory, for example `admin/target/admin-1.0-SNAPSHOT.jar`, `gateway/target/gateway-1.0-SNAPSHOT.jar`, and `project/target/project-1.0-SNAPSHOT.jar`.

### 3. Run the Services
```bash
# Run the gateway (default port 80)
java -jar gateway/target/gateway-*.jar

# Run the core short-link service (default port 8002)
java -jar project/target/project-*.jar

# Run the administration service (default port 8000)
java -jar admin/target/admin-*.jar
```
> When using an IDE (IntelliJ IDEA/Eclipse), the corresponding `main` methods can be run directly.

### 4. API Documentation
After the services start, access Swagger UI (Knife4j) at:
- **Gateway**: `http://localhost:80/doc.html`
- **Short-link service**: `http://localhost:8002/doc.html`
- **Administration**: `http://localhost:8000/doc.html`

## Key Features
- **Short-link generation** (regular, distributed lock, and batch generation)
- **Short-link redirection** (cache-penetration protection, PV/UV analytics, visitor device/network information)
- **Group management** (query the number of links in a group)
- **Recycle bin** (soft deletion and recovery)
- **Rate limiting** (Sentinel + Redis)
- **Distributed locks** (Redisson)
- **Asynchronous analytics** (RocketMQ)

## Unit Tests
The project integrates Spring Boot Test and MyBatis-Plus Test:
```bash
mvn test -Dtest=*
```
Write or extend tests as needed.
