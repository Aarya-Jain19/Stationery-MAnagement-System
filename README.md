# 📚 Stationery Management System

[![Java](https://img.shields.io/badge/Java-17-orange.svg)]()
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.4-blue.svg)]()
[![React](https://img.shields.io/badge/React-18-blue.svg)]()
[![Docker](https://img.shields.io/badge/Docker-Enabled-blue.svg)]()
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)]()

The **Stationery Management System** is a full-stack, microservices-based web application designed to streamline stationery inventory control and request workflows within an educational or corporate environment. 

The application provides a modern React interface with role-based dashboards:
*   **Students** can browse the catalog, submit multi-item stationery requests, and track request status.
*   **Administrators** can manage stationery catalog items, monitor low-stock levels, approve/reject requests, and mark requests as physically fulfilled. Approved requests dynamically trigger real-time stock deductions.

---

## 🏗️ System Architecture

This project is built using a decentralized **Microservices Architecture** to ensure loose coupling, independent scalability, and high availability.

```mermaid
flowchart TD
    subgraph Client Layer
        Browser["React Web App (Port 3000)"]
    end

    subgraph Edge Layer
        Gateway["API Gateway (Port 8085)"]
    end

    subgraph Service Registry & Config
        Eureka["Eureka Discovery Server (Port 8761)"]
        Config["Config Server (Port 8888)"]
    end

    subgraph Core Services
        Auth["Auth Service (Port 8081)"]
        Inventory["Inventory Service (Port 8082)"]
        Request["Request Service (Port 8083)"]
    end

    subgraph Database Layer
        AuthDB[("MySQL: stationery_auth")]
        InvDB[("MySQL: stationery_inventory")]
        ReqDB[("MySQL: stationery_request")]
    end

    Browser -->|API Requests| Gateway
    Gateway -->|Service Discovery| Eureka
    
    Gateway -->|Route: /api/auth/**| Auth
    Gateway -->|Route: /api/inventory/**| Inventory
    Gateway -->|Route: /api/requests/**| Request
    
    Auth -.->|Fetches Config| Config
    Inventory -.->|Fetches Config| Config
    Request -.->|Fetches Config| Config
    Gateway -.->|Fetches Config| Config

    Auth --> AuthDB
    Inventory --> InvDB
    Request --> ReqDB
    
    Request -->|OpenFeign Client with Resilience4j| Inventory
```

*   **API Gateway (`api-gateway`)**: The unified entry point for all frontend client traffic (exposed on port `8085`). It routes requests based on context paths and handles CORS configuration via [CorsConfig.java](file:///c:/Users/asus/OneDrive/Desktop/Sprint/stationery-management-system/backend/api-gateway/src/main/java/com/stationery/gateway/config/CorsConfig.java).
*   **Eureka Discovery Server (`eureka-server`)**: Service registry (port `8761`) allowing microservices to discover and communicate with one another dynamically.
*   **Config Server (`config-server`)**: Centralized configuration hub (port `8888`) that hosts native property files from the local [backend/config-repo](file:///c:/Users/asus/OneDrive/Desktop/Sprint/stationery-management-system/backend/config-repo) directory.
*   **Auth Service (`auth-service`)**: Handles identity accounts (port `8081`), BCrypt password hashing, user registration, and JWT token issuance.
*   **Inventory Service (`inventory-service`)**: Manages the stationery items catalog (port `8082`), available quantities, minimum stock metrics, and deductions.
*   **Request Service (`request-service`)**: Tracks student requests (port `8083`) and communicates with the Inventory Service via **OpenFeign** during request approvals.

*For in-depth architectural patterns, see [architecture.md](file:///c:/Users/asus/OneDrive/Desktop/Sprint/stationery-management-system/docs/architecture.md).*

---

## 🛠️ Technology Stack

*   **Frontend**: React 18, Vite, React Router, Axios, TailwindCSS
*   **Backend**: Java 17, Spring Boot 3.2.4, Spring Cloud (Gateway, Eureka Discovery, OpenFeign, Config Server)
*   **Fault Tolerance**: Resilience4j (Circuit Breaker, Retry)
*   **Security**: Spring Security, JWT (JSON Web Tokens), BCrypt Hashing
*   **Database**: MySQL 8.0 (Database-per-Service)
*   **CI/CD & Quality**: Jenkins, SonarQube, Docker, Docker Compose
*   **Testing**: JUnit 5, Mockito

---

## 🚀 Getting Started

### Prerequisites
Make sure the following tools are installed on your host system:
*   [Docker Desktop](https://www.docker.com/products/docker-desktop/) (includes Docker Compose)
*   [Java 17 JDK](https://adoptium.net/temurin/releases/?version=17) & [Maven 3.x](https://maven.apache.org/download.cgi) (optional, for local manual executions)
*   [Node.js (v20+)](https://nodejs.org/) & [npm](https://www.npmjs.com/) (optional, for local frontend run)

---

### Method A: Single Command Run (Docker Compose)

Run the following command at the root directory of the project to build all services and start the containers:

```bash
docker compose up -d --build
```

#### Deterministic Healthcheck Boot Sequence
To avoid race conditions, the [docker-compose.yml](file:///c:/Users/asus/OneDrive/Desktop/Sprint/stationery-management-system/docker-compose.yml) enforces a strict startup order:
1.  **MySQL Database (`stationery_mysql`)** starts and binds to host port `3307`.
2.  **Config Server (`config-server`)** starts and is polled at `http://localhost:8888/application/default` until it returns a healthy response.
3.  **Eureka Server (`eureka-server`)** starts once the Config Server is healthy.
4.  **Backend Microservices** start in parallel only after both Config and Eureka servers pass health checks.
5.  **Frontend App (`frontend`)** starts up once the API Gateway is online at `http://localhost:8080/actuator/health`.

#### Ports Reference Matrix

Once Docker Compose finishes starting, you can access the system components at these locations:

| Component | Host Port | Protocol | Public Endpoint |
| :--- | :--- | :--- | :--- |
| **Frontend Portal** | `3000` | HTTP | [http://localhost:3000](http://localhost:3000) |
| **API Gateway** | `8085` | HTTP | [http://localhost:8085](http://localhost:8085) |
| **Eureka Registry** | `8761` | HTTP | [http://localhost:8761](http://localhost:8761) |
| **Config Server** | `8888` | HTTP | [http://localhost:8888](http://localhost:8888) |
| **MySQL Database** | `3307` | TCP/JDBC | Binds to `localhost:3307` |

---

### Method B: Manual Local Setup (For Development)

If you are debugging locally, make sure a MySQL database is running and configured, then:

#### 1. Compile Backend Services
Navigate to the `backend/` directory and package the microservices:
```bash
cd backend
./mvnw clean package -DskipTests
```
*(On Windows cmd, use `mvnw.cmd`)*

#### 2. Run Backend Services in Order
Start each compiled service JAR in separate terminals:
```bash
# 1. Config Server
java -jar config-server/target/config-server-0.0.1-SNAPSHOT.jar

# 2. Eureka Server
java -jar eureka-server/target/eureka-server-0.0.1-SNAPSHOT.jar

# 3. Core microservices and Gateway
java -jar auth-service/target/auth-service-0.0.1-SNAPSHOT.jar
java -jar inventory-service/target/inventory-service-0.0.1-SNAPSHOT.jar
java -jar request-service/target/request-service-0.0.1-SNAPSHOT.jar
java -jar api-gateway/target/api-gateway-0.0.1-SNAPSHOT.jar
```

#### 3. Run Frontend Local Development Server
Navigate to the `frontend/` directory, install dependencies, and run:
```bash
cd frontend
npm install
npm run dev
```

---

## 🗄️ Database Schemas & Isolation

Following the **Database-per-Service** design, each service manages its own isolated MySQL schema:
*   **Auth DB (`stationery_auth`)**: Stores credentials and users. Password hashes are generated via BCrypt.
*   **Inventory DB (`stationery_inventory`)**: Manages items catalog, stock balances, and stock audit logs.
*   **Request DB (`stationery_request`)**: Tracks orders, line-items, and request lifecycle audit logs.

*For table columns, indexing structures, and relational models, see [database-schema.md](file:///c:/Users/asus/OneDrive/Desktop/Sprint/stationery-management-system/docs/database-schema.md) and SQL initializers in [mysql](file:///c:/Users/asus/OneDrive/Desktop/Sprint/stationery-management-system/mysql).*

---

## 🔌 API Endpoints & Routes

The API Gateway routes traffic according to context paths:
*   **Auth Routes** (`/api/auth/**`): Users registration, login, logout, refresh tokens, and audit logs.
*   **Inventory Routes** (`/api/inventory/**`): Manage items catalog (Admin only) or view/retrieve items (Student and Admin).
*   **Request Routes** (`/api/requests/**`): Submit requests (Student), view history, approve/reject/fulfill requests (Admin).

*For a full listing of endpoint paths, parameters, payloads, and role authorization policies, see [api-contracts.md](file:///c:/Users/asus/OneDrive/Desktop/Sprint/stationery-management-system/docs/api-contracts.md).*

---

## 🛡️ Resilience & Fault Tolerance

The system incorporates **Resilience4j Circuit Breaker** and **Retry** policies on OpenFeign integrations between the `request-service` and `inventory-service` (configured in [request-service.yml](file:///c:/Users/asus/OneDrive/Desktop/Sprint/stationery-management-system/backend/config-repo/request-service.yml)):
*   **Circuit Breaker**: Trips when the failure rate threshold reaches `50%` over a sliding window of `10` calls. The open circuit state is maintained for `10` seconds before testing calls in half-open state.
*   **Retry**: Automatically retries failed inter-service requests up to `3` times with a `2` second delay.

---

## 📊 Logging & Auditing

To maintain compliance and ease debugging, the system implements a dual-layer logging layout:
*   **Database-Level Audit Logs**: Logs actions like login/logout, stock updates, and request submissions. These are strictly append-only tables (`audit_logs`, `auth_audit_logs`, and `inventory_audit_logs`).
*   **Application-Level Logs**: Structured logging implemented via Lombok `@Slf4j` annotations.

*For implementation details, refer to [audit-logging.md](file:///c:/Users/asus/OneDrive/Desktop/Sprint/stationery-management-system/docs/audit-logging.md).*

---

## 🧪 Testing & Code Quality

### Automated Testing
*   **Unit Tests**: Run unit and integration tests locally by navigating to the `backend/` directory:
    ```bash
    mvn clean test
    ```
*   **Integration Client**: A standalone integration script is provided at [InventoryApiTest.java](file:///c:/Users/asus/OneDrive/Desktop/Sprint/stationery-management-system/InventoryApiTest.java) to test authentication and item deletion flows using native Java HTTP clients.
    ```bash
    java InventoryApiTest.java
    ```

### CI/CD Pipeline
The project utilizes a declarative [Jenkinsfile](file:///c:/Users/asus/OneDrive/Desktop/Sprint/stationery-management-system/Jenkinsfile) containing pipeline stages for code Checkout, Workspace Clean, Backend Compilation, Backend Unit Testing, Frontend Compilation, Docker Image Construction, Deploy, and Deployment Verification.

### Code Quality Analysis
Static code analysis, vulnerability checking, and coverage are integrated using SonarQube, configured inside [sonarqube/sonar-project.properties](file:///c:/Users/asus/OneDrive/Desktop/Sprint/stationery-management-system/sonarqube/sonar-project.properties).
