# Setup & Deployment Guide
## Arch Clinical Analytics (ACA) — Cancer Trial Case Management System
**Document Version:** 1.0.0  
**Target Audience:** Developers, QA Engineers, DevOps Engineers, and Clients  
**System Status:** Production Ready

---

## 1. Project Overview

### Project Name
**Arch Clinical Analytics (ACA)**

### Purpose of the Project
Arch Clinical Analytics (ACA) is a full-stack web application designed for medical researchers to manage and track clinical trial cases for cancer patients. The system enforces a rigid multi-phase workflow from early screening up to final evidence upload and case approval, ensuring data completeness, secure binary file management, and regulatory compliance.

### Business Objective
- **Standardize Data Collection:** Enforce sequential 6-step wizard validation for case attributes, clinical metrics, pathology results, and diagnostic scans.
- **Role-Based Workflows:** Restrict critical actions (case creation, editing, submission, and validation) to authorized roles.
- **Regulatory Compliance:** Provide immutable logs of all entity state adjustments and user actions to satisfy **FDA 21 CFR Part 11** guidelines for electronic clinical trials.
- **Machine-Aided Research:** Incorporate machine detection metrics and scoring sheets (such as breast Bi-RADS rows) into clinical trials.

### Key Features
- **6-Step Trial Case Wizard:** Interactive step-by-step progress tracking:
  - *Step 1:* Patient Consent & Demographics (OPD Bi-RADS scoring)
  - *Step 2:* Medical Images (CT scans, X-rays, MRIs, biopsies)
  - *Step 3:* Radiology Video Sequences (Ultrasounds, PACS viewer links)
  - *Step 4:* Operative Findings (Surgery videos, OT Bi-RADS, Machine Detection result)
  - *Step 5:* Clinical Data Protocol (CDP baseline samples & IHC markers)
  - *Step 6:* Final Evidence & Outcome Reports (Frozen methods, histopathology)
- **Early Submission Gate:** Business rules allow early submission at Step 4 if machine detection is negative, or positive with no CDP requested.
- **Double Audit Logging:** Custom Aspect-Oriented (AOP) entity auditing combined with manual service-level activity logs.
- **Audit Immutability:** Database-level trigger preventing deletion or updates of auditing data.
- **File Storage Safety:** Secure AWS S3 pre-signed URL system (15-min TTL) ensuring binary media is never exposed directly.
- **Postman API Collection:** Built-in endpoint collection for QA testing (`ACA_API_Collection.postman_collection.json`).

### Technology Stack

| Layer | Component | Technology | Version |
| :--- | :--- | :--- | :--- |
| **Backend** | Runtime Environment | Java JDK | 17 |
| | Core Framework | Spring Boot | 3.2.3 |
| | Security | Spring Security | 3.2.3 |
| | Object Mapping | MapStruct / Lombok | 1.5.5.Final / 1.18.30 |
| **Database** | Database Engine | PostgreSQL (Production/Dev-PG) | 15+ (Local: 5433, Prod: 5432) |
| | In-Memory Database | H2 (Dev Local/Tests) | 2.x |
| | Schema Migrations | Flyway | 9.x |
| **Storage** | Cloud Storage | AWS S3 SDK v2 / LocalStack | 2.25.60 |
| **Frontend** | Build Tool | Vite | 5.1.4 |
| | UI Library | React | 18.2.0 |
| | Styling | Tailwind CSS & Vanilla CSS | 3.4.1 |
| | Routing | React Router DOM | 6.22.0 |
| | HTTP Client | Axios (with Interceptors) | 1.6.7 |
| | State Cache | TanStack React Query | 5.24.1 |

---

## 2. System Architecture

### High-Level Architecture Overview
The ACA application implements a classic decoupled single-page application (SPA) frontend and a headless REST API backend. The system utilizes relational tables for transactional data and AWS S3 object storage for binary assets.

```mermaid
graph TD
    Client["React Frontend (Vite)"] -->|"HTTPS + JWT"| Gateway["Spring Security Filters"]
    Gateway -->|"Intercept & Validate"| Controllers["REST Controllers"]
    Controllers --> Service["Business Logic Services"]
    Service --> Repo["Spring Data JPA Repositories"]
    Repo --> DB[("PostgreSQL Database")]
    
    Service -->|"Pre-signed URLs & Uploads"| S3Service["File Storage Service"]
    S3Service -->|"AWS SDK v2 API"| S3[("AWS S3 Bucket")]
    
    AOP["AuditAspect (Spring AOP)"] -->|"Intercept Saves/Deletes"| Repo
    AOP -->|"Entity State Audit"| AuditTable[("Audit Logs Table")]
    Service -->|"Activity Log Entry"| ActivityTable[("Activity Logs Table")]

    style Client fill:#4A90D9,color:#fff,stroke:#333,stroke-width:2px
    style Controllers fill:#50C878,color:#fff,stroke:#333,stroke-width:2px
    style Service fill:#FFB347,color:#fff,stroke:#333,stroke-width:2px
    style DB fill:#9B59B6,color:#fff,stroke:#333,stroke-width:2px
    style S3 fill:#F39C12,color:#fff,stroke:#333,stroke-width:2px
```

### Component Details
- **Frontend SPA:** Standard React pages. Features a stateful authentication context that coordinates JWT storage in browser local storage and handles automatic token refresh during 401 exceptions.
- **Backend API:** Layered architecture (Controller $\rightarrow$ Service $\rightarrow$ Repository). Uses Spring Security with a custom JWT filter to parse Bearer tokens on every incoming request.
- **Database Trigger Immobility:** To satisfy strict compliance audit trail expectations (21 CFR Part 11), a database trigger intercepts modifications on `audit_logs` and `user_activity_logs` tables and aborts updates/deletes with a PostgreSQL exception.
- **AWS S3 Gateway:** Files are uploaded to S3 folders named after case IDs. To view files, the backend produces pre-signed URLs valid for 15 minutes, preventing static URL exposure.

---

## 3. Prerequisites

Review the baseline environment requirements before setting up your development environment.

| Component | Minimum Version | Recommended Version | Scope | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Operating System** | Windows 10 / macOS 12 | Windows 11 / macOS 14 | Host | Core OS environment |
| **Java SDK** | JDK 17 | JDK 17 (Temurin OpenJDK) | Backend | Backend compiler and JVM |
| **Node.js** | v18.0.0 (LTS) | v20.x.x (LTS) | Frontend | Frontend build tool runtime |
| **NPM** | v9.0.0 | v10.x.x | Frontend | Frontend package manager |
| **Maven** | v3.8.0 | v3.9.x | Backend | Dependency assembly and builder |
| **PostgreSQL** | v15.0 | v16.x | Database | Relational database (local & prod) |
| **Docker** | v20.10.x | Desktop v4.26+ | DevOps / Dev | Docker Compose & LocalStack containerization |
| **Git** | v2.30.0 | v2.43.0 | VCS | Version control management |
| **IDE** | VS Code / Eclipse | IntelliJ IDEA Ultimate | IDE | Coding environment |
| **Browser** | Chromium Engine | Google Chrome / Firefox | Frontend | DevTools & UI rendering |

---

## 4. Repository Setup

Follow these steps to clone, configure, and understand the structure of the repository.

### Repository Clone Steps
Open your command line interface and run:
```bash
# Clone the repository
git clone <repository_url> aca-dev

# Navigate to the workspace root
cd aca-dev
```

### Branching Strategy
The project follows standard **GitFlow** conventions:
- **`main`**: Production-ready code. Matches current deployments.
- **`develop`**: Integration branch for features. Always keep up-to-date.
- **`feature/<name>`**: Feature branches. Checked out from `develop` and merged back via Pull Request.
- **`release/<version>`**: Release preparation. Checked out from `develop`, merged to `main` and `develop`.
- **`hotfix/<name>`**: Immediate production patching. Checked out from `main`, merged to `main` and `develop`.

### Git Configuration (Line Endings)
To ensure scripts execute properly across cross-platform environments (Windows/macOS/Linux), configure Git to handle line endings correctly:
```bash
# For Windows developers
git config core.autocrlf true

# For macOS/Linux developers
git config core.autocrlf input
```

### Access Requirements
- **Git Access:** Ensure your SSH key or access token is configured in GitHub/GitLab.
- **Artifact Registries:** If working within private registries, place your credentials inside `~/.m2/settings.xml`.

### Repository Structure Explanation
The workspace is split into two major component folders:
```
aca-dev/
├── backend/                           ← Backend Workspace (Maven Parent)
│   ├── pom.xml                        ← Maven dependency declaration
│   └── src/
│       ├── main/
│       │   ├── java/com/aca/          ← Spring Boot Java classes
│       │   │   ├── config/            ← Security, AOP, S3, DataSeeder configurations
│       │   │   ├── controller/        ← REST Endpoints (6)
│       │   │   ├── service/           ← Business logic (CaseService, AuthService)
│       │   │   ├── model/             ← JPA Entities (15) and Request/Response DTOs
│       │   │   ├── repository/        ← Spring Data JPA Repositories (13)
│       │   │   └── security/          ← JWT token providers and filters
│       │   └── resources/
│       │       ├── application.yml    ← Main config (default Postgres on 5433)
│       │       ├── application-local.yml ← Local dev profile (H2 database)
│       │       ├── application-prod.yml  ← Production profile (Postgres on 5432)
│       │       └── db/migration/      ← Flyway SQL Migrations (8 files)
│       └── test/                      ← Automated Tests (JUnit 5 + Mockito)
│
├── frontend/                          ← Frontend Workspace (Vite + React)
│   ├── package.json                   ← Frontend dependencies
│   ├── vite.config.js                 ← Dev server & proxy settings (localhost:8080)
│   ├── tailwind.config.js             ← TailwindCSS design tokens
│   ├── src/
│   │   ├── api/                       ← Axios instance & endpoint definitions
│   │   ├── context/                   ← React Context (AuthContext)
│   │   ├── pages/                     ← Auth, Case Wizard steps, Dashboard, Users
│   │   └── components/                ← Shared layouts, modals, tables, badges
│   └── index.html                     ← SPA entry page
│
├── ACA_API_Collection.json            ← Postman endpoint collection
├── README.md                          ← Readme summary
└── aca_backend_analysis.md            ← Code quality analysis report
```

---

## 5. Environment Configuration

### Environment Variables Table
Ensure these configurations are defined in the host OS or in local config parameters:

| Variable Name | Default Value (Dev) | Scope | Purpose |
| :--- | :--- | :--- | :--- |
| `SPRING_PROFILES_ACTIVE` | `local` | Backend | Sets the active configuration profile (`local`, `dev`, `prod`, `test`) |
| `DB_URL` | `jdbc:postgresql://localhost:5433/arc%20db` | Backend | JDBC connection string to the database |
| `DB_USERNAME` | `postgres` | Backend | Database login username |
| `DB_PASSWORD` | `Md@9534353440` | Backend | Database login password |
| `APP_TIMEZONE` | `Asia/Kolkata` | Backend | System timezone for audit timestamps |
| `APP_JWT_SECRET` | `ACASecretKey2024ACASecretKey2024...` | Backend | Signing key for HS512 JWT (Min 512 bits) |
| `S3_ENABLED` | `false` | Backend | Toggles S3 logic (`true`/`false`). Local H2 falls back to LocalStack |
| `S3_BUCKET` | `aca-local` | Backend | Target AWS S3 bucket name |
| `S3_REGION` | `ap-south-1` | Backend | Target AWS S3 region |

### Sample `.env` Configuration File
Create a `.env` file in the `frontend/` directory to control client-side environment configurations if needed:
```env
# Vite environment variable template
VITE_API_BASE_URL=/api
VITE_APP_NAME="Arch Clinical Analytics"
```

Create a `.env` in the `backend/` directory or pass these properties as System arguments when starting the server:
```properties
# Backend env template
SPRING_PROFILES_ACTIVE=local
APP_TIMEZONE=Asia/Kolkata
APP_JWT_SECRET=MySuperSecretLongJWTKeyThatIsAtLeast512BitsLongForHS512ValidationString
```

### Application Properties Configuration
Spring Boot loads [application.yml](file:///c:/Users/mdsha/Downloads/aca-be-dev/aca-dev/backend/src/main/resources/application.yml) as its core configuration. Key profiles control the databases:

1. **`local` Profile ([application-local.yml](file:///c:/Users/mdsha/Downloads/aca-be-dev/aca-dev/backend/src/main/resources/application-local.yml)):**
   - Active during local development.
   - Runs an in-memory **H2 database** (`jdbc:h2:mem:acadb`).
   - S3 is deactivated (`app.s3.enabled=false`) and routes to mock LocalStack configuration.
2. **`prod` Profile ([application-prod.yml](file:///c:/Users/mdsha/Downloads/aca-be-dev/aca-dev/backend/src/main/resources/application-prod.yml)):**
   - Connects to standard **PostgreSQL** on port 5432.
   - Sets `hibernate.ddl-auto` to `none` (migrations managed externally or via Flyway).
   - Deactivates SQL logging and enables standard error message encapsulation.

### Secret Management Guidelines
> [!WARNING]
> **Never commit plain passwords or secrets to Git.**
> The hardcoded JWT secret inside `application.yml` (`ACASecretKey2024...`) is a high-risk security code smell.
> In staging and production environments, always override JWT secret and database credentials using runtime environment variables or Docker Secrets.

---

## 6. Database Setup

The ACA application supports two modes: H2 in-memory (requires zero installation) and PostgreSQL (standard for production/dev-pg).

### PostgreSQL Installation
If installing PostgreSQL locally:
1. Download PostgreSQL 15 or 16 from the [Official PostgreSQL Site](https://www.postgresql.org/download/).
2. During installation, set the default port to `5433` (development configuration default) or change the URL in your configuration to match your default port `5432`.
3. Ensure the Command Line Tools (`psql`) are added to your environment `PATH`.

### Database Creation Commands
Log into PostgreSQL as `postgres` superuser and run the following:
```sql
-- Create the local development database (note the double quotes for name containing a space)
CREATE DATABASE "arc db";

-- Create the staging/production database
CREATE DATABASE acadb;
```

### User Creation & Permissions Setup
Assign database users and privileges:
```sql
-- Create development user matching application.yml defaults
CREATE USER postgres WITH PASSWORD 'Md@9534353440';
GRANT ALL PRIVILEGES ON DATABASE "arc db" TO postgres;

-- Create production/staging database user
CREATE USER aca_user WITH PASSWORD 'aca_password';
GRANT ALL PRIVILEGES ON DATABASE acadb TO aca_user;
```

### Schema Initialization & Migrations (Flyway)
- **H2 Local Profile:** The database schema is generated automatically on application startup using Hibernate's `ddl-auto: create-drop`. Flyway is disabled by default.
- **Production/PostgreSQL Profiles:** To enable database migrations and avoid automatic schema changes:
  1. Open [application.yml](file:///c:/Users/mdsha/Downloads/aca-be-dev/aca-dev/backend/src/main/resources/application.yml) and set `spring.flyway.enabled: true`.
  2. Set `spring.jpa.hibernate.ddl-auto: validate` (or `none`).
  3. Ensure the migration files located in `db/migration/` are executed in order.

### Flyway Migrations List
The following SQL scripts will execute sequentially when Flyway is enabled:
- `V1__init.sql`: Creates core entities (`users`, `cases`, `patient_data`, `medical_images`, `radiology_data`, `birads_rows`, etc.).
- `V7__add_case_workflow_fields.sql`: Introduces workflow attributes like `rejection_reason` and `assigned_to_id`.
- `V8__security_enhancements.sql`: Sets up `refresh_tokens` and `password_reset_tokens` tables.
- `V9__dashboard_indexes.sql`: Optimizes search parameters for case status, trial types, and created dates.
- `V10__search_filter_indexes.sql`: Speeds up regex criteria lookups on patient attributes.
- `V11__cfr_compliance_audit_logs.sql`: Implements FDA 21 CFR compliance fields and the audit logs block trigger.
- `V13__remove_ip_address_and_add_audit_source.sql`: Cleans up audit telemetry fields.
- `V14__separate_audit_and_activity_logs.sql`: Splits data-level audits (`audit_logs`) from controller user activities (`user_activity_logs`).

### Sample SQL Validation Commands
Test connection and data validity with these commands:
```sql
-- Check seeded user accounts
SELECT username, email, role, active FROM users;

-- View cases and current steps
SELECT case_id, trial_type, status, current_step FROM cases ORDER BY updated_at DESC;

-- Verify immutable audit trigger (should throw an exception)
DELETE FROM audit_logs;
```

---

## 7. Backend Setup

Follow these steps to download dependencies, compile, and execute the Spring Boot REST API.

### Dependency Installation
Open a terminal in the `backend/` directory:
```bash
# Run from backend folder
cd backend

# Force resolve all dependencies and plugins
mvn dependency:resolve
```

### Build Commands
Compile the application and package it into an executable JAR:
```bash
# Compile and build clean JAR, skipping tests for quick packaging
mvn clean package -DskipTests

# Build JAR with active unit tests execution
mvn clean package
```
The resulting artifact is created under `backend/target/aca-backend-1.0.0.jar`.

### Run Commands
Run the Spring Boot application using different profiles:

```bash
# Run Option 1: In-Memory H2 Database (Recommended for quick testing)
mvn spring-boot:run -Dspring-boot.run.profiles=local

# Run Option 2: Default profile (requires Local PostgreSQL running on 5433)
mvn spring-boot:run

# Run Option 3: Production profile (requires Local PostgreSQL running on 5432)
mvn spring-boot:run -Dspring-boot.run.profiles=prod
```

### Logging Configuration
Logs are handled by SLF4J/Logback. In the `local` and `dev` profiles, SQL commands print to stdout:
```yaml
spring:
  jpa:
    show-sql: true
    properties:
      hibernate:
        format_sql: false
```
In the `prod` profile, logs are optimized to console output at `INFO` level to prevent performance degradation:
```yaml
logging:
  level:
    com.aca: INFO
```

### Common Startup Issues & Troubleshooting
1. **`Database 'arc db' connection failed`:** PostgreSQL might not be running on port `5433` or database has not been initialized.
   - *Fix:* Verify that PostgreSQL service is started (`pg_ctl` or Services panel) and port matching is correct.
2. **`Address already in use: bind`:** Another service is running on port `8080`.
   - *Fix:* Locate the process occupying port `8080` (`netstat -ano | findstr 8080`) and terminate it, or change the server port in application properties using `server.port=8081`.

---

## 8. Frontend Setup

The frontend is built using React 18, Vite 5, and TailwindCSS 3.4.

### Dependency Installation
Navigate to the `frontend/` directory and install the packages listed in `package.json`:
```bash
# Navigate to the frontend directory
cd frontend

# Install package dependencies
npm install
```

### Local Development Server
Launch the local Vite server:
```bash
npm run dev
```
The frontend dev server starts on **`http://localhost:5173`**.

> [!NOTE]
> Vite configuration defines a proxy target `http://localhost:8080` for any path prefix matching `/api`.
> This routes frontend API requests (e.g. `/api/auth/login`) directly to the backend without CORS problems in development.

### Production Build Steps
Compile the React code into optimized, production-ready static assets:
```bash
# Compile code to /dist folder
npm run build

# Preview the compiled production build locally
npm run preview
```

### Common Frontend Issues and Fixes
1. **`Vite dev server port 5173 occupied`:** Another terminal instance is running Vite.
   - *Fix:* Enter `y` when prompted to launch on the next available port (e.g. `5174`), or terminate the conflicting process.
2. **`Axios network error on /api`:** Vite starts but requests fail because the backend server is offline.
   - *Fix:* Ensure the Spring Boot backend has successfully booted on `http://localhost:8080` before executing operations on the frontend dashboard.

---

## 9. API Configuration

The REST API endpoints require Bearer Token authorization, except for registration, login, and password resets.

### Base URLs
- **Development Proxy URL:** `http://localhost:5173/api`
- **Direct Backend URL:** `http://localhost:8080/api`

### Authentication Setup
A client logs in by posting credentials to `/api/auth/login`. On a successful login, the server responds with a JSON wrapper containing an Access Token and a Refresh Token:

```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "token": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJhZG1pbiIsImlhdCI...",
    "refreshToken": "4a51e600-b6f1-4db8-b5b6-72bb58ff1500",
    "user": {
      "id": 1,
      "username": "admin",
      "fullName": "Admin User",
      "email": "admin@aca.com",
      "role": "ADMIN"
    }
  }
}
```

### Authorization Flow
- **Access Token:** Must be attached to all subsequent request headers as a Bearer authorization token:
  ```http
  Authorization: Bearer <jwt_access_token>
  ```
- **Token Expiry & Refresh:** The Access Token is valid for 1 hour. If a request returns `401 Unauthorized`, the Axios interceptor interceptor (`axiosInstance.js`) pauses queue operations, posts the UUID `refreshToken` to `/api/auth/refresh`, updates the token variables, and retries the original request. The Refresh Token is valid for 7 days.

### Swagger/OpenAPI Access
To enable Swagger API explorer in development (recommended architecture improvement), add the dependency to `pom.xml`:
```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.3.0</version>
</dependency>
```
Once added, API endpoints can be visualised at:
- **Swagger UI Console:** `http://localhost:8080/swagger-ui/index.html`
- **API Spec Docs:** `http://localhost:8080/v3/api-docs`

### Postman Setup
The file **`ACA_API_Collection.postman_collection.json`** is located in the root of the project workspace.
1. Open Postman.
2. Click **Import** and select the JSON file from the root directory.
3. Configure the environment variable `baseUrl` to point to `http://localhost:8080`.
4. Run authorization requests first to capture tokens into active memory variables.

---

## 10. External Services Configuration

The core external service used in ACA is **AWS S3** for uploading diagnostic material.

### AWS S3 Configuration
S3 file storage is active in the `dev` and `prod` profiles, but deactivated in `local` (H2).
When active, it is configured using properties under `app.s3` inside [application.yml](file:///c:/Users/mdsha/Downloads/aca-be-dev/aca-dev/backend/src/main/resources/application.yml):
```yaml
app:
  s3:
    enabled: true
    region: ap-south-1
    bucket: aca-prod
    presigned-url-expiration-minutes: 15
```

### AWS Credentials Setup
The application uses AWS SDK v2 [S3Config.java](file:///c:/Users/mdsha/Downloads/aca-be-dev/aca-dev/backend/src/main/java/com/aca/config/S3Config.java) to construct the S3 client:
1. **Configured AWS Profile:** If `app.s3.profile` has a value, it builds credentials using a `ProfileCredentialsProvider`. Configure your profile locally:
   ```bash
   aws configure --profile S3_access-026090552539
   ```
2. **Default Credentials Chain:** If no profile is configured, it falls back to the `DefaultCredentialsProvider` which searches credentials in this order:
   - System Properties (`aws.accessKeyId` and `aws.secretAccessKey`)
   - Environment Variables (`AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`)
   - Shared Credentials file (`~/.aws/credentials`)
   - Amazon ECS Container or EC2 Instance Profile IAM roles

### Local S3 Emulation (LocalStack)
For local testing when `app.s3.enabled: false`, the backend switches to [LocalS3Config.java](file:///c:/Users/mdsha/Downloads/aca-be-dev/aca-dev/backend/src/main/java/com/aca/config/LocalS3Config.java) which overrides client endpoints to target LocalStack:
```java
.endpointOverride(URI.create("http://localhost:4566"))
.credentialsProvider(AnonymousCredentialsProvider.create())
```
Ensure LocalStack is running in your Docker engine to test S3 mocks locally:
```bash
docker run --name localstack -d -p 4566:4566 localstack/localstack
```

---

## 11. Running the Complete Application

To run the application locally from scratch:

```mermaid
sequenceDiagram
    participant OS as Operating System
    participant DB as Postgres/H2
    participant BE as Spring Boot (8080)
    participant FE as Vite (5173)
    
    OS->>DB: Start Database Service
    Note over DB: Postgres Port 5433 or H2 in-memory
    OS->>BE: mvn spring-boot:run -Dspring-boot.run.profiles=local
    Note over BE: DataSeeder inserts admin & users
    OS->>FE: npm run dev
    Note over FE: Proxy points to localhost:8080
    FE->>BE: /api/auth/login (Admin credentials)
    BE-->>FE: JWT response + user details
```

### Startup Sequence
1. **Step 1: Start Database:** Ensure local PostgreSQL is running (`pg_isready`) or bypass this by using the `local` profile (which runs H2 in-memory).
2. **Step 2: Start Backend API:**
   ```bash
   cd backend
   mvn spring-boot:run -Dspring-boot.run.profiles=local
   ```
   Wait for console output indicating successful startup:
   `Started AcaApplication in X seconds`
3. **Step 3: Start Frontend SPA:**
   ```bash
   cd ../frontend
   npm run dev
   ```

### Verification & Health Check Endpoints
Verify that the services are online:
- **Backend Health Check:** `http://localhost:8080/actuator/health` (Should return `{"status":"UP"}`)
- **H2 Console Check (Dev-only):** `http://localhost:8080/h2-console`
  - *JDBC URL:* `jdbc:h2:mem:acadb`
  - *Username:* `sa`
  - *Password:* (empty)
- **Frontend Dashboard Page:** `http://localhost:5173`

### Smoke Testing Checklist
After starting the application, run these validation steps:
1. Open `http://localhost:5173` in a browser.
2. Log in using the admin account: `admin` / `admin123`.
3. Verify that the KPI cards load metrics without displaying console connection errors.
4. Go to **Cases**, click **New Case**, select **Breast**, and create it.
5. Save Step 1 (Patient Data) with mock values and verify that Step 1 updates to complete.
6. Open a separate browser tab, navigate to `http://localhost:8080/actuator/health`, and verify that the backend is active.

---

## 12. Testing Guide

The system includes automated backend tests written with JUnit 5 and Mockito, located in `backend/src/test/java/com/aca/`.

### Active Test Files
- **`AcaApplicationTests.java`:** Verifies that the Spring container boots successfully using the `test` profile context.
- **`UserControllerTest.java`:** Validates user account creation, search API access rules, and soft delete locks.
- **`CaseControllerTest.java`:** Verifies case wizard API responses and validation logic.
- **`CaseAssignmentAndSubmissionTest.java`:** Performs detailed workflow validation, status updates, permissions checks, and step transitions.
- **`PasswordResetTest.java`:** Exercises password reset token validity rules, usage tracking, and expiry timers.
- **`AuditLogControllerTest.java`:** Verifies CFR audit trail search logic and pagination controls.

### Test Execution Command
Run the tests from the `backend/` directory:
```bash
# Run backend tests
mvn test
```
The test execution logs will display in the console, and test report summaries will be written to `backend/target/surefire-reports/`.

---

## 13. Deployment Guide

### JAR Build Generation
Build a standalone executable JAR containing all dependencies and web server configurations:
```bash
cd backend
mvn clean package
```
Verify the generated file: `target/aca-backend-1.0.0.jar`. Run it directly:
```bash
java -jar target/aca-backend-1.0.0.jar --spring.profiles.active=prod
```

### Docker Setup
To run the complete system in isolated containers, create these files in the root directory:

**1. Backend Dockerfile (`backend/Dockerfile`):**
```dockerfile
FROM eclipse-temurin:17-jdk-jammy AS build
WORKDIR /workspace
COPY . .
RUN ./mvnw clean package -DskipTests

FROM eclipse-temurin:17-jre-jammy
WORKDIR /app
COPY --from=build /workspace/target/aca-backend-1.0.0.jar aca-backend.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "aca-backend.jar", "--spring.profiles.active=prod"]
```

**2. Frontend Dockerfile (`frontend/Dockerfile`):**
```dockerfile
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
# Copy custom Nginx conf to handle Vite API routing proxy
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

**3. Frontend Nginx configuration (`frontend/nginx.conf`):**
```nginx
server {
    listen 80;
    server_name localhost;

    location / {
        root /usr/share/nginx/html;
        index index.html index.htm;
        try_files $uri $uri/ /index.html;
    }

    location /api {
        proxy_pass http://backend:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

**4. Orchestration (`docker-compose.yml`):**
```yaml
version: '3.8'

services:
  database:
    image: postgres:15-alpine
    container_name: aca-database
    environment:
      POSTGRES_DB: acadb
      POSTGRES_USER: aca_user
      POSTGRES_PASSWORD: aca_password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  backend:
    build: ./backend
    container_name: aca-backend
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://database:5432/acadb
      SPRING_DATASOURCE_USERNAME: aca_user
      SPRING_DATASOURCE_PASSWORD: aca_password
      APP_JWT_SECRET: ProductionSecretKeyForHS512JWTAuthenticationThatMustBeExtremelyLongAndSecure
      S3_ENABLED: "false"
    depends_on:
      - database

  frontend:
    build: ./frontend
    container_name: aca-frontend
    ports:
      - "80:80"
    depends_on:
      - backend

volumes:
  postgres_data:
```

Launch the stack using Docker Compose:
```bash
docker compose up --build -d
```

### Rollback Procedure
If a deployment fails:
1. Revert the production container tags to the previous stable release version:
   ```bash
   docker compose down
   # Change tags in docker-compose.yml to previous working build (e.g. v1.0.1 -> v1.0.0)
   docker compose up -d
   ```
2. If schema updates occurred, restore the database backup taken before deployment:
   ```bash
   pg_restore -h database -U aca_user -d acadb backup_before_release.dump
   ```

---

## 14. Troubleshooting Guide

Review this reference table for common environment and runtime issues.

| Issue | Possible Cause | Resolution |
| :--- | :--- | :--- |
| **`Connection refused to localhost:5433`** | PostgreSQL is running on standard port `5432` instead of dev default `5433`. | Update URL in [application.yml](file:///c:/Users/mdsha/Downloads/aca-be-dev/aca-dev/backend/src/main/resources/application.yml) to `jdbc:postgresql://localhost:5432/arc%20db`, or adjust local Postgres port. |
| **`Database name contains spaces error`** | The JDBC driver failed to parse the local database name `arc db`. | Ensure the database URL encodes spaces as `%20`: `jdbc:postgresql://localhost:5433/arc%20db`. |
| **`S3 AWS Access Key is missing`** | S3 is active in the current profile, but AWS credentials are not configured. | Run local development with `-Dspring-boot.run.profiles=local` (H2 & disabled S3), or run `aws configure` to define your credentials. |
| **`Audit logs are immutable exception`** | A developer or database administrator attempted to run `UPDATE` or `DELETE` on the audit logs. | This is expected behavior. The trigger `prevent_audit_log_modification()` blocks all modifications to comply with 21 CFR Part 11. |
| **`CORS Policy Blocked Request`** | The client origin is not whitelisted in `SecurityConfig.java`. | Add your client origin URL to the CORS configurations in `SecurityConfig.java` or run the frontend on a whitelisted port (`5173`). |
| **`JWT Token Expired Immediately`** | System times do not match. | Verify that the host timezone matches `${APP_TIMEZONE:Asia/Kolkata}`. |
| **`OutOfMemoryError on Large CSV Export`** | Exporting a large dataset load all database records into server memory. | Increase Java heap size (`-Xmx2g`), or implement chunked stream processing in `ExportService.java`. |

---

## 15. Security Best Practices

### Credential Management
- **Never commit secrets:** Always inject passwords, client keys, and JWT signing keys using runtime environment variables or vault tools.
- **Encrypt database connection strings:** Use tools like Jasypt to encrypt database secrets inside YAML configurations.

### API Security
- **Secure CORS Whitelist:** Avoid wildcard origins (`*`) or unencrypted HTTP IP addresses in production. Always enforce `HTTPS` client endpoints.
- **Restrict Actuator Endpoints:** Expose only `/actuator/health` to public monitors. Ensure other actuator endpoints require administrative privileges.
- **Rate Limiting:** Protect `/api/auth/login` and `/api/auth/forgot-password` from brute-force attacks by implementing rate-limiting filters (e.g. Bucket4j).

### Database Security
- **Principle of Least Privilege:** Do not run application connections as the database superuser (`postgres`). Connect using a dedicated database user (e.g. `aca_user`) restricted to the target schema.
- **Enforce Immutable Logs:** Ensure that database triggers blocking modifications on the audit trail are never dropped or bypassed in production.

### Access Control (RBAC)
- **Layered Validation:** Do not rely on frontend UI path locks. Always validate user permissions in the backend using Spring Security annotations like `@PreAuthorize` or direct roles checks inside service classes.

---

## 16. Developer Onboarding Guide

### New Developer Setup Checklist
1. [ ] Install the required Java JDK 17, Node.js (v18+), Maven, and Git engines.
2. [ ] Add your SSH key to GitHub to access the repository.
3. [ ] Clone the repository and navigate to the project directory.
4. [ ] Open PostgreSQL CLI and create the local development database `"arc db"`.
5. [ ] Open the workspace in your IDE (IntelliJ IDEA recommended).
6. [ ] Navigate to `backend/` and run `mvn clean test` to verify the environment.
7. [ ] Start the backend server using the `local` profile to verify the H2 database setup.
8. [ ] Navigate to `frontend/`, run `npm install`, and start the development server using `npm run dev`.
9. [ ] Log in at `http://localhost:5173` using user credentials: `admin` / `admin123`.

### Access Requirements
- Git repository write permission.
- AWS Sandbox IAM access keys with S3 bucket write permission (only if testing real S3 configurations).

### Verification Steps
Run the following test scenario to verify that your environment is set up correctly:
1. Log in to the application as a Clinical Researcher (`clinical_researcher` / `clinical_researcher123`).
2. Create a new case and fill in the patient demographics in Step 1.
3. Verify that the case details are saved and a unique case ID matching `TRL-YYYY-XXXX` is generated.
4. Log out and log back in as an Admin (`admin` / `admin123`).
5. Open the **Audit Logs** tab and verify that your case creation action was logged with the correct timestamp.

### Expected Setup Time
- **Environment and Tooling Setup:** 45 minutes.
- **Database and Workspace Import:** 20 minutes.
- **Application Build & First Execution:** 15 minutes.
- **Total Expected Setup Time:** **1.5 hours**

---

## 17. Appendix

### Useful Commands Cheat Sheet

**Backend (Maven):**
```bash
# Clean builds, compile, and execute tests
mvn clean test

# Run Spring Boot app with specific active profiles
mvn spring-boot:run -Dspring-boot.run.profiles=local

# Clean target folder and pack JAR
mvn clean package -DskipTests

# View dependency tree hierarchy
mvn dependency:tree
```

**Frontend (NPM):**
```bash
# Install package dependencies
npm install

# Run the Vite local dev server
npm run dev

# Compile React assets for production
npm run build

# Run code style linter check
npm run lint
```

### Seeded Credentials Reference

| Role | Username | Default Password | Primary Use Case |
| :--- | :--- | :--- | :--- |
| **Admin** | `admin` | `admin123` | User administration, case review, data validation, audit reviews |
| **Manager** | `manager` | `manager123` | Case assignments, approvals, audit reviews |
| **Clinical Researcher** | `clinical_researcher` | `clinical_researcher123` | Case creation, wizard updates, case submissions |
| **Basic Researcher** | `basic_researcher` | `basic_researcher123` | Read-only access to case files and reports |

### Folder Structure Diagram
```
aca-dev/
├── backend/
│   ├── src/main/java/com/aca/
│   │   ├── config/             <-- Configuration properties and AOP settings
│   │   ├── controller/         <-- REST Endpoint Controllers
│   │   ├── model/              <-- Database JPA Entities and Request DTOs
│   │   ├── repository/         <-- Spring Data JPA Repositories
│   │   ├── security/           <-- Security providers and JWT filters
│   │   └── service/            <-- Case and User workflow logic
│   └── src/main/resources/
│       ├── db/migration/       <-- Flyway schema migrations scripts
│       └── application.yml     <-- App configurations
└── frontend/
    ├── src/
    │   ├── api/                <-- Axios client configurations and APIs list
    │   ├── components/         <-- Shared layouts and elements
    │   ├── context/            <-- App wide state providers
    │   └── pages/              <-- Main web pages views
    ├── tailwind.config.js      <-- Tailwind styling tokens
    └── vite.config.js          <-- Vite server configurations
```

---

*This document is maintained by the Senior Technical Architect. For questions or modifications, please submit a pull request against the `develop` branch.*
