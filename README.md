<h1 align="center">Hi there, I'm Daniel Díaz 👋</h1>

<p align="center">
  <b>Final-Year Software Engineering Student (10th Semester) | Backend Developer (Java 21 & Spring Boot)</b><br>
  Focused on <b>Hexagonal Architecture</b>, <b>Concurrency Control</b>, and <b>Automated Testing</b>.<br>
  📍 Bogotá, Colombia
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21" />
  <img src="https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white" alt="Spring Boot 3.5" />
</p>

---

## 👨‍💻 About Me

I am a final-year Software Engineering student (**10th / final semester**) and Software Analysis & Development technologist (SENA), focused on backend development with **Java 21** and **Spring Boot**.

I learn software engineering by building end-to-end backend systems and solving real domain problems:
- 🏛️ **Hexagonal Architecture (Ports & Adapters)**: Decoupling domain rules and application use cases from frameworks and persistence details.
- ⚡ **Concurrency & Transactional Integrity**: Preventing scheduling overlaps and race conditions with database pessimistic locking (`PESSIMISTIC_WRITE`) and explicit transaction boundaries.
- 🔐 **Enterprise Security**: Implementing stateless JWT authentication, role-based access control (RBAC), TOTP MFA, and column-level encryption for sensitive data.
- 🧪 **Automated Testing**: Validating business logic and persistence against real containerized databases using **JUnit 5**, **Mockito**, and **Testcontainers**.

---

## 🛠️ Skills & Technologies

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,postgres,redis,docker,git,github,gradle,postman,idea,linux" alt="Tech Skills" />
</p>

- **Languages & Frameworks**: Java 21, Spring Boot 3.5, Spring Data JPA, Spring Security, Spring Web, MapStruct, Lombok, Gradle.
- **Architecture & Design**: Hexagonal Architecture (Ports & Adapters), Clean Architecture, Tactical DDD, SOLID, Pessimistic Locking.
- **Databases & Cache**: PostgreSQL 17, Redis, Flyway (Versioned Migrations), 3NF Relational Modeling.
- **Testing & Quality**: JUnit 5, Mockito, Testcontainers (PostgreSQL & Redis).
- **Security & Tooling**: JWT (Stateless), RBAC, MFA / TOTP, AES-256 Encryption, Docker, Docker Compose, Git, GitHub, Linux CLI, Postman.

---

## 🚀 Featured Project

### 💇‍♀️ [SalonDeBelleza — Appointment & Resource Management API](https://github.com/2rns4s/salon-de-belleza) `[Work in Progress 🚧]`
> *Enterprise booking backend built with Hexagonal Architecture to resolve employee shifts, required service skills, and station availability without overlapping conflicts.*

- **Hexagonal Architecture (Ports & Adapters)**: Strict separation across *Domain* (entities, business invariants, ports, typed domain exceptions), *Application* (transactional use cases), and *Infrastructure* (versioned REST controllers and JPA adapters with MapStruct).
- **Scheduling & Concurrency Engine**: Validates employee shifts, service qualifications, and physical station availability in real time, using database pessimistic locking (`PESSIMISTIC_WRITE`) to prevent double bookings.
- **Enterprise Security**: Stateless JWT authentication with RBAC, Multi-Factor Authentication (**MFA / TOTP**) via Google Authenticator, and database column-level **AES-256 encryption** for sensitive customer PII.
- **Asynchronous Domain Events**: Transaction-bound events (`@TransactionalEventListener(phase = AFTER_COMMIT)`) triggering automated SMS notifications via **Twilio**.
- **Persistence & Testing**: PostgreSQL 17 with 6 **Flyway** versioned migrations, Redis caching, unit tests with JUnit 5/Mockito, and end-to-end integration tests using **Testcontainers**.
- **Stack**: `Java 21` • `Spring Boot 3.5` • `Spring Security` • `PostgreSQL 17` • `Redis` • `Flyway` • `Twilio SDK` • `Testcontainers` • `Docker`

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
