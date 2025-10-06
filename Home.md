## golang-rest-api-with-mysql

**golang-rest-api-with-mysql** is an open-source Go (Golang) project that demonstrates how to build a full-featured RESTful API backed by MySQL, with a strong focus on authentication, authorization, and clean architecture. It integrates JWT-based authentication, role-based access control (RBAC), and fine-grained permission-based access control. The repository also emphasizes best practices in testing, security, deployment, and scalable API design. ([[GitHub](https://github.com/jmrashed/golang-rest-api-with-mysql/)][1])

---

### Overview & Purpose

The goal of this project is to provide a robust template or starter kit for building secure, production-ready backend APIs in Go. It addresses many of the common concerns in real-world applications, such as:

* Stateless authentication with access and refresh tokens
* Role- and permission-based access control
* Secure handling of user credentials (bcrypt hashing)
* Token renewal and revocation (multi-device logout)
* Input validation, error handling, and response consistency
* Rate limiting, caching, pagination, and query optimizations
* Deployment readiness (Docker, configuration management, migrations, logging)
* Automated testing (unit and integration)
* Clean architecture and modular layering of business logic, data access, and HTTP layer

Because it is structured and documented well, it is suitable as a learning resource, reference, or foundation for new projects.

---

### Key Features

* **JWT-based Authentication**
  Uses short-lived access tokens (e.g. 15 minutes) and longer-lived refresh tokens (e.g. 7 days), stored securely (hashed) on server side for verification and revocation. ([[GitHub](https://github.com/jmrashed/golang-rest-api-with-mysql/)][1])
* **Role-Based Access Control (RBAC)**
  Users can be assigned roles (e.g. admin, moderator, user) which govern broad permission sets. ([[GitHub](https://github.com/jmrashed/golang-rest-api-with-mysql/)][1])
* **Permission-Based Access Control**
  For fine-grained control, actions are gated by permissions (e.g. `read_users`, `write_todos`, etc.). ([[GitHub](https://github.com/jmrashed/golang-rest-api-with-mysql/)][1])
* **Clean Architecture**
  Clear separation of concerns into layers: handlers (HTTP), services (business logic), repositories (data access), models/DTOs, middleware, etc. ([[GitHub](https://github.com/jmrashed/golang-rest-api-with-mysql/)][1])
* **Testing Infrastructure**
  Includes unit tests and integration tests across modules, with support for coverage reports. ([[GitHub](https://github.com/jmrashed/golang-rest-api-with-mysql/)][1])
* **Security & Input Validation**
  Enforces strong password rules, structured validation of inputs, CORS, error handling, and ensures secure token storage. ([[GitHub](https://github.com/jmrashed/golang-rest-api-with-mysql/)][1])
* **Performance and Scalability**
  Rate limiting (e.g. 60 requests per minute), caching, indexing, pagination, and efficient DB connection pooling. ([[GitHub](https://github.com/jmrashed/golang-rest-api-with-mysql/)][1])
* **Deployment & DevOps Support**
  Docker & Docker Compose files, environment variable management, migration and seeding scripts, logging, health checks, and CI/CD readiness. ([[GitHub](https://github.com/jmrashed/golang-rest-api-with-mysql/)][1])

---

### Architecture & Project Structure

The repository is organized in a modular manner. Some of the key directories include:

* `auth/` — authentication and token utilities
* `middleware/` — HTTP middleware for auth, role, permission checks
* `handlers/` — HTTP handlers / controllers
* `service/` — business logic services
* `repository/` — database access layer
* `model/` — data models and DTOs
* `route/` — routing definition
* `schema/` — database schema / migration files
* `tests/` — test suites
* `static/`, `docs/`, and other support folders
* `Dockerfile`, `docker-compose.yml`, `Makefile` and configuration files
* Entry point: `main.go` ([[GitHub](https://github.com/jmrashed/golang-rest-api-with-mysql/)][1])

This layering ensures that changes in one layer (e.g. database) don’t ripple unnecessarily into others (e.g. HTTP handlers), improving maintainability and testability.

---

### API Endpoints

Some of the main API endpoints are:

#### Public Endpoints

* `POST /api/v1/register` — register a new user
* `POST /api/v1/login` — login and receive tokens
* `POST /api/v1/refresh` — refresh expired access token
* `GET /health` — health check

#### Protected Endpoints (require authentication)

* `GET /api/v1/profile` — get user profile
* `PUT /api/v1/profile` — update profile
* `POST /api/v1/change-password` — change user password
* `POST /api/v1/logout` — logout current session
* `POST /api/v1/logout-all` — logout from all sessions

#### Role / Permission-Based Endpoints

* Endpoints under `/api/v1/admin/*` — accessible only to admin role
* Endpoints under `/api/v1/moderator/*` — moderator or admin
* Endpoints under `/api/v1/todos/*` — controlled by permissions related to “todos” operations ([[GitHub](https://github.com/jmrashed/golang-rest-api-with-mysql/)][1])

Detailed API contracts and request/response schemas are documented in the repository’s API documentation files (e.g. `API_DOCUMENTATION.md`, OpenAPI/Swagger definitions). ([[GitHub](https://github.com/jmrashed/golang-rest-api-with-mysql/)][1])

---

### Authentication & Token Workflow

* **Access Token**
  Contains user identity, roles, permissions, and expires in a short duration (e.g. 15 minutes).

* **Refresh Token**
  Longer-lived token (e.g. 7 days), stored (hashed) on server side. Allows issuance of new access tokens when the old one expires.

* **Logout / Revoke Logic**
  The implementation supports multi-device logout by invalidating refresh tokens stored in DB.

Middleware layers enforce checks in sequence:

1. CORS
2. JWT (access token) validation
3. Role-based check
4. Permission-based check ([[GitHub](https://github.com/jmrashed/golang-rest-api-with-mysql/)][1])

---

### Database Schema

The project models a relational schema with key tables such as:

* `users` — user account records
* `roles` — system roles (e.g. admin, user)
* `permissions` — discrete rights
* `user_roles` — mapping users to roles
* `role_permissions` — mapping roles to permissions
* `refresh_tokens` — secure storage for refresh tokens (hashed)

This schema supports dynamic assignment of roles and permissions per user. ([[GitHub](https://github.com/jmrashed/golang-rest-api-with-mysql/)][1])

---

### Testing & Quality Assurance

* Individual modules have their own test suites (e.g. `auth`, `middleware`, `handlers`)
* Full integration tests run across all modules
* Support for race detection and coverage reporting
* Linting, security scanning (e.g. `gosec`), and formatting tools are configured via `Makefile` and CI scripts ([[GitHub](https://github.com/jmrashed/golang-rest-api-with-mysql/)][1])

---

### Deployment & Usage

* Clone the repository
* Copy `.env.example` to `.env` and configure credentials and secrets
* Create the MySQL database (e.g. `goblog`)
* Run locally via `go run main.go` or `make run`
* Alternatively, use `docker-compose up -d` to spin up the API + MySQL containers
* Use Swagger UI or Postman for API testing
* For production: build with optimized flags, enable HTTPS, configure reverse proxies, monitoring, backups, etc.

The repository includes Docker, migration scripts, health checks, logging, and other production-ready utilities. ([[GitHub](https://github.com/jmrashed/golang-rest-api-with-mysql/)][1])

---

### License & Community

The project is licensed under the **MIT License**, allowing free usage, modification, and distribution. ([[GitHub](https://github.com/jmrashed/golang-rest-api-with-mysql/)][1])

While the repository currently has no stars or forks, it serves as a strong reference template for developers building Go-based APIs with a focus on security and architecture. ([[GitHub](https://github.com/jmrashed/golang-rest-api-with-mysql/)][1])

 