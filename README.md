# <h1 align="center">Hi there, I'm Daniel Díaz 👋</h1>

<p align="center">
  <b>Software Engineering Student | Backend Developer (Java 21 & Spring Boot)</b><br>
  Passionate about <b>Hexagonal Architecture</b>, <b>Transactional Integrity</b>, and <b>Clean Code</b>.<br>
  📍 Bogotá, Colombia
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21" />
  <img src="https://img.shields.io/badge/Spring_Boot-3.x-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white" alt="Spring Boot" />
</p>

---

## 👨‍💻 About Me

I am a Software Engineering student (*9th semester*) and Software Analysis & Development technologist, focused on backend development with **Java 21** and the **Spring Boot** ecosystem.

I believe the best way to master software engineering is by building real, non-trivial systems from the ground up:
- 🏛️ **Clean & Hexagonal Architecture**: Practicing strict decoupling between domain business rules and infrastructure frameworks.
- ⚡ **Concurrency & Data Consistency**: Exploring database locking mechanisms (`SELECT FOR UPDATE`), idempotency controls, and double-entry bookkeeping to prevent financial race conditions.
- 🧪 **Testing as a Core Habit**: Validating logic with real PostgreSQL instances using **Testcontainers** and enforcing architecture boundaries with **ArchUnit**.
- 📚 **Continuous Learner**: Actively studying technical literature on distributed systems, microservices, and enterprise resilience patterns.

---

## 🛠️ Skills & Technologies

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,postgres,redis,docker,githubactions,git,gradle,postman,idea" alt="Tech Skills" />
</p>

### Core & Hands-on (Applied in my projects)
- **Languages & Frameworks**: Java 21, Spring Boot (3.x), Spring Data JPA / JDBC, Spring Security, Gradle, MapStruct, Lombok.
- **Architecture & Design**: Hexagonal Architecture (Ports & Adapters), DDD (Tactical Patterns), Pessimistic Locking, Idempotency Pattern, SOLID.
- **Databases & Cache**: PostgreSQL 17, Redis, Flyway (Versioned Migrations), 3NF Normalization.
- **Testing & Quality**: JUnit 5, Testcontainers, ArchUnit, Mockito, Qodana.
- **Security & DevOps**: Docker, Docker Compose, GitHub Actions CI/CD, JWT, TOTP MFA (Google Authenticator), AES-256 DB Encryption.

### Currently Exploring & Studying (Hands-on Labs)
- **Distributed Architectures**: Spring Cloud Gateway, OAuth2 / OIDC (Spring Authorization Server), Resilience4j (Circuit Breakers), Distributed Sessions with Redis.

---

## 🚀 Projects

### 🔨 Active Projects (In Continuous Development)

#### 🏦 1. [Bank System — Core Banking Engine](https://github.com/2rns4s) `[Work in Progress 🚧]`
> *A transactional banking engine focused on solving high-concurrency balance updates and transactional safety using Hexagonal Architecture.*

- **Pessimistic Locking (`SELECT FOR UPDATE`)**: Implemented database row locking to guarantee atomic transfers and eliminate race conditions on simultaneous debits/credits.
- **Idempotency with Redis**: Designed an `Idempotency-Key` filter caching request tokens in Redis to safely discard duplicate network requests.
- **Double-Entry Ledger**: Each transfer generates balanced, immutable `DEBIT` and `CREDIT` ledger records for financial auditability.
- **ArchUnit Architectural Tests**: Automated tests that strictly enforce layer boundaries, verifying that core domain classes have zero dependencies on frameworks or adapters.
- **CI/CD Pipeline**: GitHub Actions workflow with staged fast unit tests and integration tests on real PostgreSQL instances via **Testcontainers**.
- **Stack**: `Java 21` • `Spring Boot` • `PostgreSQL 17` • `Redis` • `Flyway` • `Testcontainers` • `ArchUnit` • `Docker Compose`

---

#### 💇‍♀️ 2. [SalonDeBelleza — Appointment & Resource Management API](https://github.com/2rns4s/salon-de-belleza) `[Work in Progress 🚧]`
> *Enterprise booking backend resolving employee shifts, qualification checks, and station availability.*

- **Scheduling & Concurrency Engine**: Business validation to verify employee shifts, required service skills, and physical station conflicts in real-time.
- **Enterprise Security**: Stateless authentication with JWT, Multi-Factor Authentication (**MFA / TOTP**) via Google Authenticator, and database column-level **AES-256 encryption** for sensitive customer PII.
- **Asynchronous Domain Events**: Transaction-bound events (`@TransactionalEventListener(phase = AFTER_COMMIT)`) triggering automated SMS notifications via **Twilio**.
- **Flyway Migrations & Testcontainers**: 6 versioned database migrations tested end-to-end against containerized PostgreSQL environments.
- **Stack**: `Java 21` • `Spring Boot 3.5` • `Spring Security` • `PostgreSQL 17` • `Flyway` • `Twilio SDK` • `Testcontainers` • `Docker`

---

### 📚 Study Labs & Guided Explorations

#### ☁️ 3. [Microservices Architecture Lab](https://github.com/2rns4s) `[Learning Lab 📖]`
> *Hands-on exploration following specialized literature and reference architectures to understand distributed system building blocks.*

- **Reactive Gateway**: Experimenting with **Spring Cloud Gateway** for dynamic route forwarding and downstream token propagation via `TokenRelay`.
- **Identity & Auth**: Setting up an independent **Spring Authorization Server** implementing OAuth2 / OpenID Connect with JWKS signing.
- **Fault Tolerance**: Implementing **Resilience4j** circuit breakers to safeguard services during latency or downstream failure.
- **Distributed State**: Centralized session storage utilizing **Spring Session Data Redis**.
- **Stack**: `Java 21` • `Spring Cloud Gateway` • `Spring Authorization Server` • `Resilience4j` • `Redis` • `Docker Compose`

---

## 📊 GitHub Analytics

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=2rns4s&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="Daniel's GitHub Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=2rns4s&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="Top Languages" />
</p>

---

<p align="center">
  <i>"Focusing on engineering fundamentals: architecture, concurrency, and testing."</i>
</p>
