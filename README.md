# Spring Boot Book Seller

[![CI](https://github.com/oguztopalli/spring-boot-book-seller/actions/workflows/ci.yml/badge.svg)](https://github.com/oguztopalli/spring-boot-book-seller/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Java](https://img.shields.io/badge/Java-11-orange.svg)](build.gradle)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-2.6.2-brightgreen.svg)](build.gradle)

A stateless **Java 11 / Spring Boot 2.6** REST API for a book storefront, implementing JWT authentication (HS512), dual-filter Spring Security authorization (public JWT + internal API key), role-based access control (`USER`, `ADMIN`, `SYSTEM_MANAGER`), and PostgreSQL persistence via Spring Data JPA.

**Companion Frontend:** [`angular-book-seller`](https://github.com/oguztopalli/angular-book-seller) (Angular 13 + TypeScript + Bootstrap 5 client consuming this API).

---

## Security & Request Architecture

The application enforces stateless sessions (`SessionCreationPolicy.STATELESS`) with two custom `OncePerRequestFilter` implementations registered before `UsernamePasswordAuthenticationFilter` in [`SecurityConfig`](src/main/java/com/oguztopalli/springbootbookseller/security/SecurityConfig.java):

```mermaid
flowchart LR
    Client["HTTP Client / Angular SPA"] --> InternalFilter["InternalApiAuthenticationFilter\n(/api/internal/** only)"]
    InternalFilter -->|"Valid Bearer Internal Key\n-> ROLE_SYSTEM_MANAGER"| JwtFilter["JwtAuthorizationFilter\n(skips /api/internal/**)"]
    JwtFilter -->|"Valid HS512 JWT\n-> UserPrincipal + Role"| AuthZ["Spring Security Authorization\n(Role-Based Rules)"]
    AuthZ --> Controllers["REST Controllers\n(Auth / Book / Purchase / Internal)"]
    Controllers --> Services["Service Layer\n(BCrypt, JPA Transactions)"]
    Services --> Postgres[("PostgreSQL\nusers · books · purchase_history")]
```

### Role & Access Matrix

| Role | Assigned By | Access Scope |
| --- | --- | --- |
| *(Anonymous)* | Public | `POST /api/authentication/sign-up`, `POST /api/authentication/sign-in`, `GET /api/book` |
| `USER` | Default on sign-up | Authenticated user endpoints including `POST /api/purchase-history` and `GET /api/purchase-history` |
| `ADMIN` | Promoted via internal API | All `USER` endpoints + book catalog management (`POST /api/book`, `DELETE /api/book/{bookId}`) |
| `SYSTEM_MANAGER` | `InternalApiAuthenticationFilter` (static Bearer key) | Internal administrative operations (`/api/internal/**`) |

### JWT Token Details

Implemented in [`JwtProvider`](src/main/java/com/oguztopalli/springbootbookseller/security/jwt/JwtProvider.java):

- **Algorithm:** HMAC-SHA512 (`HS512`) signed with `app.jwt.secret`
- **Claims:** `sub` (username), `roles` (comma-separated granted authorities), `userId` (database ID), `exp` (configurable via `app.jwt.expiration-in-ms`, default 24 hours / `86400000` ms)
- **Transport:** `Authorization: Bearer <token>` header extracted by [`SecurityUtils`](src/main/java/com/oguztopalli/springbootbookseller/util/SecurityUtils.java)

---

## REST API Reference

| Method | Endpoint | Auth / Role | Controller | Description |
| --- | --- | --- | --- | --- |
| `POST` | `/api/authentication/sign-up` | Public | [`AuthenticationController`](src/main/java/com/oguztopalli/springbootbookseller/controller/AuthenticationController.java) | Register a new `USER` (BCrypt-hashed password). Returns `201 Created` or `409 Conflict` if username exists. |
| `POST` | `/api/authentication/sign-in` | Public | [`AuthenticationController`](src/main/java/com/oguztopalli/springbootbookseller/controller/AuthenticationController.java) | Authenticate credentials and return user details with a signed JWT in the `token` field (`200 OK`). |
| `GET` | `/api/book` | Public | [`BookController`](src/main/java/com/oguztopalli/springbootbookseller/controller/BookController.java) | List all books in the catalog (`200 OK`). |
| `POST` | `/api/book` | `ADMIN` | [`BookController`](src/main/java/com/oguztopalli/springbootbookseller/controller/BookController.java) | Create or update a book (`201 Created`). |
| `DELETE` | `/api/book/{bookId}` | `ADMIN` | [`BookController`](src/main/java/com/oguztopalli/springbootbookseller/controller/BookController.java) | Delete a book by ID (`200 OK`). |
| `POST` | `/api/purchase-history` | Authenticated (`USER` / `ADMIN`) | [`PurchaseHistoryController`](src/main/java/com/oguztopalli/springbootbookseller/controller/PurchaseHistoryController.java) | Record a book purchase (`201 Created`). |
| `GET` | `/api/purchase-history` | Authenticated (`USER` / `ADMIN`) | [`PurchaseHistoryController`](src/main/java/com/oguztopalli/springbootbookseller/controller/PurchaseHistoryController.java) | Retrieve the authenticated user's purchases via [`IPurchaseItem`](src/main/java/com/oguztopalli/springbootbookseller/repository/projection/IPurchaseItem.java) JPA projection (`title`, `price`, `purchaseTime`). |
| `PUT` | `/api/internal/make-admin/{username}` | `SYSTEM_MANAGER` (Internal API Key) | [`InternalApiController`](src/main/java/com/oguztopalli/springbootbookseller/controller/InternalApiController.java) | Promote an existing user to `ADMIN` (`200 OK`). |

### Example Requests

```bash
# 1. Register a user
curl -i -X POST http://localhost:8080/api/authentication/sign-up \
  -H "Content-Type: application/json" \
  -d '{"name": "Jane Doe", "username": "jane", "password": "strong-password"}'

# 2. Sign in and obtain a JWT
curl -s -X POST http://localhost:8080/api/authentication/sign-in \
  -H "Content-Type: application/json" \
  -d '{"username": "jane", "password": "strong-password"}'

# 3. Promote user to ADMIN (requires INTERNAL_API_KEY)
curl -i -X PUT http://localhost:8080/api/internal/make-admin/jane \
  -H "Authorization: Bearer <INTERNAL_API_KEY>"

# 4. Create a book (requires ADMIN JWT)
curl -i -X POST http://localhost:8080/api/book \
  -H "Authorization: Bearer <ADMIN_JWT>" \
  -H "Content-Type: application/json" \
  -d '{"title": "Designing Data-Intensive Applications", "author": "Martin Kleppmann", "description": "Distributed systems reference", "price": 49.90}'

# 5. List all books (public)
curl -s http://localhost:8080/api/book

# 6. Record a purchase & list user's purchase history (requires USER or ADMIN JWT)
curl -i -X POST http://localhost:8080/api/purchase-history \
  -H "Authorization: Bearer <USER_JWT>" \
  -H "Content-Type: application/json" \
  -d '{"userId": 1, "bookId": 1, "price": 49.90}'

curl -s http://localhost:8080/api/purchase-history \
  -H "Authorization: Bearer <USER_JWT>"
```

---

## Tech Stack

| Layer | Technology | Version |
| --- | --- | --- |
| Language / Runtime | Java | `11` |
| Framework | Spring Boot (`web`, `security`, `data-jpa`) | `2.6.2` |
| Authentication | JJWT (`io.jsonwebtoken:jjwt`) | `0.9.1` |
| Database | PostgreSQL (`org.postgresql:postgresql`) | JDBC Driver (Spring Boot managed) |
| Build Tool | Gradle (Wrapper) | `7.4.1` |
| Boilerplate Reduction | Project Lombok | Spring Boot managed |
| Testing | JUnit 5 (`spring-boot-starter-test`, `spring-security-test`) | Spring Boot managed |

---

## Local Setup & Running

### Prerequisites

- **JDK 11**
- **PostgreSQL 13+** (local installation or Docker)

### 1. Start PostgreSQL

Using Docker (creates database `db_book` and schema `sc_book`):

```bash
docker run -d --name book-seller-postgres \
  -e POSTGRES_DB=db_book \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=change-me-local-db-password \
  -p 5432:5432 \
  postgres:15-alpine

docker exec -i book-seller-postgres \
  psql -U postgres -d db_book -c "CREATE SCHEMA IF NOT EXISTS sc_book;"
```

### 2. Configure Environment Variables

[`SpringBootBookSellerApplication`](src/main/java/com/oguztopalli/springbootbookseller/SpringBootBookSellerApplication.java) loads `application-${spring.profiles.active:default}.properties`. In the `default` profile, all sensitive values read from environment variables with safe local defaults; in the `prod` profile (`SPRING_PROFILES_ACTIVE=prod`), all variables are required:

| Environment Variable | Property | Default (`default` profile) | Description |
| --- | --- | --- | --- |
| `DB_URL` | `spring.datasource.url` | `jdbc:postgresql://localhost:5432/db_book?currentSchema=sc_book&ssl=false` | PostgreSQL JDBC connection URL |
| `DB_USER` | `spring.datasource.username` | `postgres` | PostgreSQL username |
| `DB_PASS` | `spring.datasource.password` | `change-me-local-db-password` | PostgreSQL password |
| `JWT_SECRET` | `app.jwt.secret` | `change-me-local-jwt-secret` | HMAC-SHA512 signing secret |
| `JWT_EXPIRATION_IN_MS` | `app.jwt.expiration-in-ms` | `86400000` | JWT validity duration in milliseconds (24h) |
| `INTERNAL_API_KEY` | `authentication.internal-api-key` | `change-me-local-internal-api-key` | Bearer key required for `/api/internal/**` |
| `SPRING_PROFILES_ACTIVE` | `spring.profiles.active` | `default` | Active Spring profile (`default` or `prod`) |

### 3. Run Application & Tests

```bash
# Run tests and build checks (requires a running PostgreSQL instance)
./gradlew check

# Start the API server on http://localhost:8080
./gradlew bootRun
```

---

## Türkçe Özet

**Spring Boot Book Seller**, Java 11, Spring Boot 2.6, Spring Security, JWT (HS512) ve PostgreSQL kullanılarak geliştirilmiş durumsuz (stateless) bir kitap satış REST API'sidir.

- **Güvenlik Mimarisi:** Özel `InternalApiAuthenticationFilter` ve `JwtAuthorizationFilter` zinciri ile `USER`, `ADMIN` ve `SYSTEM_MANAGER` rollerini ayırır; parolaları BCrypt ile hash'ler.
- **Temel Akışlar:** Kullanıcı kayıt/giriş (`/api/authentication/**`), herkese açık kitap listeleme ve admin kitap yönetimi (`/api/book`), kullanıcı satın alma geçmişi ve özel JPA projeksiyonu (`/api/purchase-history`) ile internal admin yetkilendirmesi (`/api/internal/make-admin/{username}`).
- **İstemci Uygulaması:** Bu API ile çalışan Angular 13 arayüzü için [`angular-book-seller`](https://github.com/oguztopalli/angular-book-seller) reposuna göz atabilirsiniz.

---

## License

Licensed under the [Apache License, Version 2.0](LICENSE).

## Maintainer

**Oğuz Topallı** — [GitHub](https://github.com/oguztopalli) | [LinkedIn](https://www.linkedin.com/in/oguztopalli/)