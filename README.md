# StockFlow – Smart Inventory & Order Management System

[![Java](https://img.shields.io/badge/Java-21-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.9-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Maven](https://img.shields.io/badge/Maven-3.9-C71A36.svg)](https://maven.apache.org/)
[![React](https://img.shields.io/badge/React-19-blue.svg)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8-purple.svg)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-38bdf8.svg)](https://tailwindcss.com/)
[![MySQL](https://img.shields.io/badge/Database-XAMPP%20MySQL-blue.svg)](https://www.apachefriends.org/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ed.svg)](https://www.docker.com/)
[![Jenkins](https://img.shields.io/badge/CI%2FCD-Jenkins%20Pipeline-red.svg)](https://www.jenkins.io/)

StockFlow is a production-grade, full-stack inventory and order management system built with **Java 21, Spring Boot 4.0.9, Apache Maven, React 19, Vite, Tailwind CSS, XAMPP MySQL, Docker Desktop, and Jenkins CI/CD**. Designed for modern warehouse management, StockFlow delivers automated inventory auditing, safety-stock alerting, multi-item order fulfillment, and negative inventory prevention.

---

## Architecture Overview

```mermaid
graph TD
    subgraph Client Layer
        UI["React + Vite + Tailwind CSS SPA<br/>(Local: 5173 / Docker: 3000)"]
    end

    subgraph Backend Layer
        API["Spring Boot 4.0.9 REST API<br/>(Port: 8085)"]
        VAL["Jakarta Validation Engine"]
        SEC["CORS & Error Handlers"]
        SVC["Business Logic & Services"]
        JPA["Spring Data JPA & Hibernate"]
    end

    subgraph Storage Layer
        DB[("XAMPP MySQL Database<br/>stockflow_db : 3306")]
    end

    subgraph DevOps & Automation
        GIT["Git Version Control"]
        MAVEN["Maven 3.9+ Automated Builds"]
        DOCKER["Docker & Docker Compose"]
        JENKINS["Jenkins CI/CD Pipeline"]
    end

    UI -->|Axios REST Calls| API
    API --> VAL
    API --> SEC
    API --> SVC
    SVC --> JPA
    JPA -->|JDBC / HikariCP| DB

    GIT --> JENKINS
    JENKINS --> MAVEN
    JENKINS --> DOCKER
    DOCKER -.->|host.docker.internal:3306| DB
```

### Port Mapping & Live Endpoints

| Service | Docker Host Port | Container Port | Local Dev Port | Live URL / Access | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Frontend UI** | **`3000`** | `80` (Nginx) | **`5173`** | [http://localhost:3000](http://localhost:3000) (Docker)<br/>[http://localhost:5173](http://localhost:5173) (Local Vite) | React 19 Single Page App |
| **Backend REST API** | **`8085`** | `8085` | **`8085`** | [http://localhost:8085](http://localhost:8085) | Spring Boot REST API |
| **MySQL Database** | **`3306`** | `3306` | **`3306`** | `localhost:3306`<br/>(`host.docker.internal:3306`) | XAMPP / MariaDB (`stockflow_db`) |
| **phpMyAdmin** | **`80`** | - | `80` | [http://localhost/phpmyadmin](http://localhost/phpmyadmin) | Database Admin GUI |
| **Jenkins CI/CD** | **`8080`** | `8080` / `50000` | `8080` | [http://localhost:8080](http://localhost:8080) | Automation Server (Optional) |

---

## Key Features

### 1. Product & Catalog Management
- Unique SKU tracking code validation.
- Category assignment with cascading referential integrity protection.
- Pricing, warehouse quantity, and customizable minimum low-stock thresholds.
- Safe deletion validation: prevents deleting products referenced in sales orders.

### 2. Category Hierarchy
- Unique category naming with full validation.
- Product count aggregation per category.
- Deletion barrier: blocks category removal if active products are associated.

### 3. Inventory & Stock Audit Ledger
- **Inbound Stock:** Add new stock batches with supplier notes.
- **Outbound Stock:** Remove damaged or transferred units.
- **Zero-Negative Protection:** Enforces strict non-negative inventory balances at the database and service layer.
- **Audit History:** Immutable chronological log of every stock movement (`IN`, `OUT`, `ADJUSTMENT`) with timestamps and before/after balances.
- **Safety Stock Alerts:** Instant visual indicators and alerts for low-stock items.

### 4. Order Processing Engine
- Multi-product line item orders with live subtotal calculation.
- Automated pre-flight stock availability verification.
- Instant stock deduction upon order creation.
- Lifecycle tracking: `PENDING` $\rightarrow$ `PROCESSING` $\rightarrow$ `COMPLETED` $\rightarrow$ `CANCELLED`.
- **Automated Stock Restoration:** When an order is cancelled, all items are automatically restored to the warehouse and audited.

### 5. Executive Dashboard
- Real-time KPI summary cards (Products, Categories, Orders, Total Units, Low-Stock Alerts, Active Revenue).
- Critical low-stock warning banners with one-click restock actions.
- Split-pane live feeds of recent orders and inventory audit events.

---

## Technology Stack

| Layer | Technology | Version | Purpose |
| :--- | :--- | :--- | :--- |
| **Backend** | Java | 21 LTS | Core runtime |
| **Framework** | Spring Boot | 4.0.9 / 4.1 | Application framework |
| **Build Tool (Backend)** | Apache Maven | 3.9+ | Automated compilation, testing, and packaging |
| **Data Access** | Spring Data JPA / Hibernate | 7.2 | ORM and persistence |
| **Database** | XAMPP MySQL / MariaDB | 10.4 | Relational storage (localhost:3306) |
| **Validation** | Jakarta Validation | 3.1 | Request data validation |
| **Frontend** | React | 19 | Single Page Application (SPA) |
| **Build Tool (Frontend)** | Vite | 8 | Blazing fast frontend bundling |
| **Styling** | Tailwind CSS | 4 | Modern utility-first CSS |
| **Routing** | React Router | 7 | Client-side page navigation |
| **HTTP Client** | Axios | 1.8 | REST API consumption |
| **Icons** | Lucide React | 1.x | Crisp dashboard iconography |
| **Containerization** | Docker & Docker Compose | Multi-stage | Full container stack orchestration |
| **CI/CD** | Jenkins | LTS | Automated build, test, and container pipeline |

---

## Project Structure

```text
StockFlow/
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/stockflow/stockflow/
│   │   │   │   ├── config/              # WebConfig (CORS), DataInitializer
│   │   │   │   ├── controller/          # REST Controllers (Dashboard, Products, Categories, Inventory, Orders)
│   │   │   │   ├── dto/                 # Request & Response Data Transfer Objects
│   │   │   │   ├── entity/              # JPA Entities (Category, Product, StockMovement, Order, OrderItem)
│   │   │   │   │   └── enums/           # OrderStatus, StockMovementType
│   │   │   │   ├── exception/           # GlobalExceptionHandler & Custom Exceptions
│   │   │   │   ├── repository/          # Spring Data JPA Repositories
│   │   │   │   ├── service/             # Transactional Business Logic Services
│   │   │   │   └── StockflowApplication.java
│   │   │   └── resources/
│   │   │       └── application.properties # Datasource, JPA, & Server configurations
│   │   └── test/                        # Automated unit and integration tests (9 tests)
│   ├── Dockerfile                       # Multi-stage Java 21 container specification
│   ├── pom.xml                          # Maven build dependencies
│   ├── run.bat                          # One-click Windows runner
│   └── mvnw.cmd                         # Maven Wrapper for Windows
├── frontend/
│   ├── src/
│   │   ├── api/                         # Axios client and API methods
│   │   ├── components/                  # Sidebar, Navbar, Modal, ConfirmModal, StatCard, Badge, Notification
│   │   ├── pages/                       # Dashboard, Products, Categories, Inventory, Orders
│   │   ├── App.jsx                      # Main routing & layout controller
│   │   ├── index.css                    # Tailwind CSS configuration
│   │   └── main.jsx
│   ├── Dockerfile                       # Production Nginx container build
│   ├── nginx.conf                       # SPA routing reverse proxy config
│   ├── package.json
│   └── vite.config.js
├── scripts/
│   └── test-api.ps1                     # Automated end-to-end PowerShell API test suite
├── docker-compose.yml                   # Multi-service stack definition (Ports 3000, 8085)
├── Jenkinsfile                          # 7-stage CI/CD pipeline
├── .env.example                         # Environment configuration template
├── .gitignore
└── README.md
```

---

## Getting Started

### Prerequisites

Ensure the following tools are installed on your machine:
- **Windows 11**
- **Java 21 LTS** (`java -version`)
- **Apache Maven 3.9+** (`mvn -v`)
- **Docker Desktop** (`docker --version`, `docker compose version`)
- **Node.js 20+** and **npm** (`node -v`, `npm -v`)
- **XAMPP** (with Apache and MySQL services running on port 3306)
- **Git** (`git --version`)
- **Jenkins** *(Optional for Phase 9 CI/CD)*

---

### Step 1: Database Setup (XAMPP MySQL)

1. Open **XAMPP Control Panel** as Administrator.
2. Click **Start** next to **MySQL** (ensure port `3306` is active and green).
3. Open `http://localhost/phpmyadmin` in your browser.
4. Verify or create database: `stockflow_db` (collation: `utf8mb4_unicode_ci`).
5. Default credentials:
   - Host: `localhost` (or `host.docker.internal` from Docker)
   - Port: `3306`
   - Username: `root`
   - Password: *(empty)*

---

### Option A: Running with Docker Compose (Recommended)

Run the entire application stack in Docker containers orchestrated via `docker-compose.yml`:

1. Ensure **XAMPP MySQL** is running on your host machine (port 3306).
2. From the project root directory, build and launch the containers in the background:
   ```powershell
   docker compose up --build -d
   ```
3. Verify running containers:
   ```powershell
   docker compose ps
   ```
   *You can also monitor both containers live in **Docker Desktop** under the `stockflow` group:*
   - **`stockflow-frontend`**: Exposed on host port `3000:80` $\rightarrow$ Open **http://localhost:3000**
   - **`stockflow-backend`**: Exposed on host port `8085:8085` $\rightarrow$ Open **http://localhost:8085**
4. To stop the container stack:
   ```powershell
   docker compose down
   ```

---

### Option B: Running Locally with Maven & Vite

If you prefer to run services individually for active development:

#### 1. Backend Execution (Spring Boot & Maven)
Open a terminal in `backend/`:
```powershell
cd backend

# Compile and run automated unit & integration tests
mvn clean test
# (or using wrapper: .\mvnw.cmd test)

# Start backend using Maven
mvn spring-boot:run
# (or using wrapper: .\mvnw.cmd spring-boot:run, or .\run.bat)
```
The backend starts on **http://localhost:8085** and seeds sample catalog data.

#### 2. Frontend Execution (React & Vite)
Open a second terminal in `frontend/`:
```powershell
cd frontend

# Install dependencies
npm install

# Start Vite development server
npm run dev
```
The React development server starts on **http://localhost:5173**.

---

### Step 3: Automated REST API Verification

To run the automated verification script testing catalog creation, inventory auditing, order fulfillment, stock deduction, order cancellation, stock restoration, and negative inventory prevention:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\test-api.ps1
```

---

## REST API Reference

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| **GET** | `/api/dashboard/stats` | Retrieve aggregated KPIs, recent orders, and stock movements |
| **GET** | `/api/products` | Query products (supports `keyword`, `categoryId`, `lowStockOnly`) |
| **GET** | `/api/products/{id}` | Retrieve individual product details |
| **GET** | `/api/products/low-stock` | Retrieve products below safety threshold |
| **POST** | `/api/products` | Create a new product (validates unique SKU) |
| **PUT** | `/api/products/{id}` | Update product details |
| **DELETE** | `/api/products/{id}` | Delete product (blocks if referenced in orders) |
| **GET** | `/api/categories` | Retrieve all categories with product counts |
| **POST** | `/api/categories` | Create category (validates unique name) |
| **PUT** | `/api/categories/{id}` | Update category |
| **DELETE** | `/api/categories/{id}` | Delete category (blocks if products are linked) |
| **POST** | `/api/inventory/{productId}/add` | Add stock units (creates audit log) |
| **POST** | `/api/inventory/{productId}/remove` | Remove stock units (prevents negative balance) |
| **GET** | `/api/inventory/movements` | Query full movement audit log (optional `productId`) |
| **GET** | `/api/orders` | Retrieve orders (optional `status` filter) |
| **GET** | `/api/orders/{id}` | Retrieve order details and items |
| **POST** | `/api/orders` | Place multi-item order (verifies & reduces stock) |
| **PATCH** | `/api/orders/{id}/status` | Update status (cancelling restores inventory) |

---

## Docker Containerization

StockFlow is containerized with multi-stage Docker builds. The backend container is configured to connect to your local host machine's XAMPP MySQL via `host.docker.internal`.

### Running with Docker Compose

1. Ensure XAMPP MySQL is running on your Windows host.
2. Build and start containers:
   ```powershell
   docker compose up --build -d
   ```
3. Access services:
   - **Frontend UI:** `http://localhost:3000`
   - **Backend API:** `http://localhost:8085`
4. Stop containers:
   ```powershell
   docker compose down
   ```

---

## Jenkins CI/CD Pipeline

The project includes a declarative `Jenkinsfile` with 7 stages:
1. **Checkout Source:** Pulls latest code from Git.
2. **Build Backend:** Runs Maven compilation.
3. **Run Backend Tests:** Executes automated JUnit and integration tests.
4. **Install Frontend Dependencies:** Runs `npm ci`.
5. **Build React Frontend:** Compiles production bundle with Vite.
6. **Build Docker Images:** Builds backend and frontend container images.
7. **Deploy Stack:** Starts or updates containers using `docker compose`.

### Setting Up Jenkins on Windows

1. Install Jenkins on Windows or run Jenkins in Docker:
   ```powershell
   docker run -d -p 8080:8080 -p 50000:50000 --name jenkins -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts
   ```
2. Navigate to `http://localhost:8080` and complete the initial setup wizard.
3. Install recommended plugins (`Git`, `Pipeline`, `NodeJS`, `Docker Pipeline`).
4. Configure Tools (**Manage Jenkins** $\rightarrow$ **Tools**):
   - **JDK:** Name `JDK-21`, configure path to JDK 21.
   - **Maven:** Name `Maven-3`, install automatically or configure Maven path.
   - **NodeJS:** Name `NodeJS-22`, install NodeJS 20+.
5. Create a new Pipeline job:
   - Click **New Item** $\rightarrow$ Name: `StockFlow-Pipeline` $\rightarrow$ Select **Pipeline**.
   - Under **Pipeline Definition**, select **Pipeline script from SCM** $\rightarrow$ **Git**.
   - Enter your repository URL.
   - Set script path to `Jenkinsfile`.
6. Click **Build Now** to execute the pipeline.

---

## Future Enhancements

- Role-Based Access Control (Admin, Warehouse Staff, Auditor).
- Barcode and QR code scanning for stock intake via mobile device camera.
- Email and webhook notifications when critical stock thresholds are breached.
- CSV and PDF export of inventory audit logs and sales invoices.
- Supplier management and automated Purchase Order (PO) generation.

---

## License

This project is licensed under the MIT License - open for personal, academic, and commercial evaluation.
