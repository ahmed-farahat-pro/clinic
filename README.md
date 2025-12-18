# 🏥 Psychiatric Appointment System - Complete Documentation

> **A comprehensive microservices-based appointment management system for psychiatric clinics with intelligent cancellation policies and penalty management.**

---

## 📋 Table of Contents

1. [System Overview](#-system-overview)
2. [Architecture](#-architecture)
3. [Technology Stack](#-technology-stack)
4. [Prerequisites](#-prerequisites)
5. [Database Schema](#-database-schema)
6. [Getting Started](#-getting-started)
7. [API Documentation](#-api-documentation)
8. [Business Logic](#-business-logic)
9. [Cancellation Policy](#-cancellation-policy)
10. [Security](#-security)
11. [Deployment](#-deployment)
12. [Monitoring](#-monitoring)
13. [Troubleshooting](#-troubleshooting)

---

## 🎯 System Overview

### What is this system?

A **microservices-based appointment booking platform** designed specifically for psychiatric clinics that enables:

- **Patients** to register, book appointments, view history, and manage cancellations
- **Doctors** to set availability, confirm appointments, and manage their schedule
- **Automated penalty system** for late cancellations (with 24-hour grace period)
- **Real-time notifications** via email/SMS for bookings and cancellations
- **Secure authentication** with role-based access control (RBAC)

### Key Features

✅ **Multi-service architecture** - Independent, scalable microservices  
✅ **Smart cancellation policies** - Automatic penalty calculation based on timing  
✅ **Payment integration ready** - Structured for payment gateway integration  
✅ **Event-driven architecture** - Asynchronous communication via RabbitMQ  
✅ **Service discovery** - Eureka for dynamic service registration  
✅ **API Gateway** - Single entry point with JWT validation  
✅ **Database per service** - Each microservice has its own PostgreSQL database  

---

## 🏗️ Architecture

### Microservices Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                          CLIENT (Web/Mobile)                     │
└─────────────────────────────────┬───────────────────────────────┘
                                  │
                                  ▼
                    ┌─────────────────────────┐
                    │   API GATEWAY (8080)    │
                    │  - JWT Validation        │
                    │  - Rate Limiting         │
                    │  - Load Balancing        │
                    └────────────┬─────────────┘
                                 │
                 ┌───────────────┼───────────────┐
                 ▼               ▼               ▼
    ┌────────────────┐  ┌────────────────┐  ┌────────────────┐
    │ AUTH SERVICE   │  │ PATIENT        │  │ DOCTOR         │
    │   (8081)       │  │ SERVICE (8082) │  │ SERVICE (8083) │
    │ PostgreSQL     │  │ PostgreSQL     │  │ PostgreSQL     │
    └────────────────┘  └────────────────┘  └────────────────┘
                                 │
                 ┌───────────────┼───────────────┐
                 ▼               ▼               ▼
    ┌────────────────┐  ┌────────────────┐  ┌────────────────┐
    │ APPOINTMENT    │  │ PAYMENT        │  │ NOTIFICATION   │
    │ SERVICE (8084) │  │ SERVICE (8085) │  │ SERVICE (8086) │
    │ PostgreSQL     │  │ PostgreSQL     │  │ (Email/SMS)    │
    └────────────────┘  └────────────────┘  └────────────────┘
            │                    │                    │
            └────────────────────┼────────────────────┘
                                 ▼
                    ┌─────────────────────────┐
                    │   RabbitMQ (5672)       │
                    │  - Event Publishing      │
                    │  - Async Communication   │
                    └─────────────────────────┘
                                 │
                    ┌────────────┴────────────┐
                    │  Eureka Server (8761)   │
                    │  Service Discovery      │
                    └─────────────────────────┘
```

### Service Communication Patterns

#### **Synchronous (REST + Feign Client)**
- Appointment → Patient (verify patient exists)
- Appointment → Doctor (check availability)
- Appointment → Payment (charge penalty)

#### **Asynchronous (RabbitMQ Events)**
- Appointment booked → Notification service sends confirmation
- Appointment cancelled → Payment service calculates penalty
- Payment completed → Notification service sends receipt

---

## 🛠️ Technology Stack

### Backend
| Technology | Version | Purpose |
|-----------|---------|---------|
| **Java** | 21 | Programming language |
| **Spring Boot** | 3.2.x | Microservices framework |
| **Spring Cloud** | 2023.0.x | Microservices infrastructure |
| **Spring Security** | 6.x | Authentication & authorization |
| **Spring Data JPA** | 3.x | ORM & database access |
| **PostgreSQL** | 15 | Primary database |
| **RabbitMQ** | 3.x | Message broker |
| **Eureka** | 4.x | Service discovery |
| **Spring Cloud Gateway** | 4.x | API Gateway |
| **OpenFeign** | 4.x | REST client |
| **Maven** | 3.9+ | Build tool |
| **Lombok** | 1.18.x | Reduce boilerplate code |
| **JWT (jjwt)** | 0.12.x | Token-based authentication |

### DevOps & Tools
| Technology | Purpose |
|-----------|---------|
| **Docker** | Containerization |
| **Docker Compose** | Multi-container orchestration |
| **Postman** | API testing |
| **pgAdmin** | PostgreSQL GUI |
| **Git** | Version control |

---

## 📦 Prerequisites

### Required Software

1. **Java Development Kit (JDK)**
   ```bash
   # Check Java version
   java -version
   # Required: OpenJDK 21 or later
   ```

2. **Maven**
   ```bash
   # Check Maven version
   mvn -version
   # Required: 3.9+
   ```

3. **Docker & Docker Compose**
   ```bash
   # Check Docker version
   docker --version
   docker-compose --version
   # Required: Docker 24+, Docker Compose 2.x
   ```

4. **PostgreSQL Client (Optional)**
   ```bash
   # For direct database access
   psql --version
   ```

5. **Git**
   ```bash
   git --version
   ```

### System Requirements

- **RAM:** Minimum 8GB (16GB recommended)
- **CPU:** 4 cores or more
- **Disk Space:** 10GB free space
- **OS:** Linux, macOS, or Windows 10/11

---

## 🗄️ Database Schema

### Database Per Service

Each microservice has its own isolated PostgreSQL database:

| Service | Database Name | Port | Tables |
|---------|--------------|------|--------|
| auth-service | `auth_db` | 5432 | users |
| patient-service | `patient_db` | 5433 | patients |
| doctor-service | `doctor_db` | 5434 | doctors, availability |
| appointment-service | `appointment_db` | 5435 | appointments, cancellation_history |
| payment-service | `payment_db` | 5436 | payments, penalties |

### Core Database Schemas

#### **1. auth_db.users**
```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    username VARCHAR(100) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    role VARCHAR(20) NOT NULL CHECK (role IN ('PATIENT', 'DOCTOR', 'ADMIN')),
    enabled BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_email ON users(email);
```

#### **2. patient_db.patients**
```sql
CREATE TABLE patients (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT UNIQUE NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    phone VARCHAR(20),
    date_of_birth DATE,
    address TEXT,
    medical_history TEXT,
    emergency_contact VARCHAR(100),
    emergency_phone VARCHAR(20),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_patients_user_id ON patients(user_id);
```

#### **3. doctor_db.doctors**
```sql
CREATE TABLE doctors (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT UNIQUE NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    specialization VARCHAR(100),
    license_number VARCHAR(50) UNIQUE,
    phone VARCHAR(20),
    consultation_fee DECIMAL(10,2) DEFAULT 0.00,
    bio TEXT,
    years_of_experience INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE availability (
    id BIGSERIAL PRIMARY KEY,
    doctor_id BIGINT NOT NULL REFERENCES doctors(id) ON DELETE CASCADE,
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP NOT NULL,
    is_booked BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT check_time_range CHECK (end_time > start_time)
);

CREATE INDEX idx_availability_doctor_id ON availability(doctor_id);
CREATE INDEX idx_availability_start_time ON availability(start_time);
CREATE INDEX idx_availability_is_booked ON availability(is_booked);
```

#### **4. appointment_db.appointments**
```sql
CREATE TABLE appointments (
    id BIGSERIAL PRIMARY KEY,
    patient_id BIGINT NOT NULL,
    doctor_id BIGINT NOT NULL,
    availability_id BIGINT,
    appointment_date_time TIMESTAMP NOT NULL,
    status VARCHAR(20) NOT NULL CHECK (status IN ('PENDING', 'CONFIRMED', 'CANCELLED', 'COMPLETED', 'NO_SHOW')),
    fee DECIMAL(10,2) NOT NULL DEFAULT 0.00,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE cancellation_history (
    id BIGSERIAL PRIMARY KEY,
    appointment_id BIGINT NOT NULL REFERENCES appointments(id) ON DELETE CASCADE,
    patient_id BIGINT NOT NULL,
    appointment_time TIMESTAMP NOT NULL,
    cancelled_at TIMESTAMP NOT NULL,
    hours_before_appointment BIGINT NOT NULL,
    penalty_type VARCHAR(20) CHECK (penalty_type IN ('NO_PENALTY', 'PARTIAL_FEE', 'FULL_FEE')),
    penalty_amount DECIMAL(10,2) DEFAULT 0.00,
    appointment_fee DECIMAL(10,2) NOT NULL,
    payment_status VARCHAR(20) CHECK (payment_status IN ('PENDING', 'PAID', 'WAIVED', 'NOT_APPLICABLE')),
    reason TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_appointments_patient_id ON appointments(patient_id);
CREATE INDEX idx_appointments_doctor_id ON appointments(doctor_id);
CREATE INDEX idx_appointments_status ON appointments(status);
CREATE INDEX idx_appointments_date_time ON appointments(appointment_date_time);
```

#### **5. payment_db.payments & penalties**
```sql
CREATE TABLE payments (
    id BIGSERIAL PRIMARY KEY,
    patient_id BIGINT NOT NULL,
    appointment_id BIGINT,
    amount DECIMAL(10,2) NOT NULL,
    payment_type VARCHAR(20) CHECK (payment_type IN ('APPOINTMENT_FEE', 'PENALTY', 'REFUND')),
    payment_method VARCHAR(50),
    transaction_id VARCHAR(100),
    status VARCHAR(20) CHECK (status IN ('PENDING', 'COMPLETED', 'FAILED', 'REFUNDED')),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE penalties (
    id BIGSERIAL PRIMARY KEY,
    patient_id BIGINT NOT NULL,
    appointment_id BIGINT NOT NULL,
    cancellation_history_id BIGINT,
    amount DECIMAL(10,2) NOT NULL,
    penalty_type VARCHAR(20) CHECK (penalty_type IN ('NO_PENALTY', 'PARTIAL_FEE', 'FULL_FEE')),
    status VARCHAR(20) CHECK (status IN ('PENDING', 'PAID', 'WAIVED')),
    payment_method VARCHAR(50),
    transaction_id VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    paid_at TIMESTAMP
);

CREATE INDEX idx_payments_patient_id ON payments(patient_id);
CREATE INDEX idx_penalties_patient_id ON penalties(patient_id);
CREATE INDEX idx_penalties_status ON penalties(status);
```

---

## 🚀 Getting Started

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-org/psychiatric-appointment-system.git
cd psychiatric-appointment-system
```

### Step 2: Start Infrastructure with Docker Compose

```bash
# Start all databases, RabbitMQ, and Eureka
docker-compose up -d

# Verify all containers are running
docker-compose ps
```

**Expected Output:**
```
NAME                    STATUS              PORTS
auth-db                 Up                  5432
patient-db              Up                  5433
doctor-db               Up                  5434
appointment-db          Up                  5435
payment-db              Up                  5436
rabbitmq                Up                  5672, 15672
eureka                  Up                  8761
```

### Step 3: Build All Microservices

```bash
# From project root, build parent POM and all modules
mvn clean install -DskipTests
```

### Step 4: Start Services in Order

#### **Option A: Manual Start (Recommended for Development)**

```bash
# Terminal 1: Discovery Service
cd discovery-service
mvn spring-boot:run

# Wait 30 seconds for Eureka to start, then...

# Terminal 2: Auth Service
cd auth-service
mvn spring-boot:run

# Terminal 3: Patient Service
cd patient-service
mvn spring-boot:run

# Terminal 4: Doctor Service
cd doctor-service
mvn spring-boot:run

# Terminal 5: Appointment Service
cd appointment-service
mvn spring-boot:run

# Terminal 6: Payment Service
cd payment-service
mvn spring-boot:run

# Terminal 7: Notification Service
cd notification-service
mvn spring-boot:run

# Terminal 8: Gateway Service (start last)
cd gateway-service
mvn spring-boot:run
```

#### **Option B: Docker Compose (Production-like)**

```bash
# After building with Maven
docker-compose -f docker-compose-full.yml up -d
```

### Step 5: Verify All Services are Running

#### **Check Eureka Dashboard**
```
http://localhost:8761
```

You should see all services registered:
- AUTH-SERVICE
- PATIENT-SERVICE
- DOCTOR-SERVICE
- APPOINTMENT-SERVICE
- PAYMENT-SERVICE
- NOTIFICATION-SERVICE
- GATEWAY-SERVICE

#### **Check RabbitMQ Management**
```
http://localhost:15672
Username: guest
Password: guest
```

#### **Health Check Endpoints**
```bash
# Via Gateway
curl http://localhost:8080/actuator/health

# Individual Services
curl http://localhost:8081/actuator/health  # Auth
curl http://localhost:8082/actuator/health  # Patient
curl http://localhost:8083/actuator/health  # Doctor
curl http://localhost:8084/actuator/health  # Appointment
curl http://localhost:8085/actuator/health  # Payment
```

---

## 📡 API Documentation

### Base URLs

| Environment | Gateway URL | Direct Service Access |
|------------|-------------|---------------------|
| Local | `http://localhost:8080` | `http://localhost:808X` |
| Production | `https://api.clinic.com` | Internal only |

### Authentication Flow

#### **1. Register Patient**
```http
POST /auth/register
Content-Type: application/json

{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "SecurePass123!",
  "role": "PATIENT",
  "firstName": "John",
  "lastName": "Doe",
  "phone": "+1234567890",
  "dateOfBirth": "1990-05-15"
}
```

**Response:**
```json
{
  "id": 1,
  "username": "john_doe",
  "email": "john@example.com",
  "role": "PATIENT",
  "createdAt": "2024-01-15T10:30:00"
}
```

#### **2. Register Doctor**
```http
POST /auth/register
Content-Type: application/json

{
  "username": "dr_smith",
  "email": "smith@clinic.com",
  "password": "DoctorPass123!",
  "role": "DOCTOR",
  "firstName": "Jane",
  "lastName": "Smith",
  "specialization": "Clinical Psychology",
  "licenseNumber": "PSY12345",
  "consultationFee": 150.00,
  "yearsOfExperience": 10
}
```

#### **3. Login**
```http
POST /auth/login
Content-Type: application/json

{
  "username": "john_doe",
  "password": "SecurePass123!"
}
```

**Response:**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "tokenType": "Bearer",
  "expiresIn": 3600,
  "userId": 1,
  "role": "PATIENT"
}
```

### Patient Endpoints

#### **Get Patient Profile**
```http
GET /api/patients/me
Authorization: Bearer {token}
```

#### **Update Patient Profile**
```http
PUT /api/patients/me
Authorization: Bearer {token}
Content-Type: application/json

{
  "phone": "+1234567890",
  "address": "123 Main St, City, State",
  "emergencyContact": "Jane Doe",
  "emergencyPhone": "+0987654321"
}
```

### Doctor Endpoints

#### **List All Doctors**
```http
GET /api/doctors
Authorization: Bearer {token}
```

**Response:**
```json
[
  {
    "id": 1,
    "firstName": "Jane",
    "lastName": "Smith",
    "specialization": "Clinical Psychology",
    "consultationFee": 150.00,
    "yearsOfExperience": 10,
    "bio": "Experienced in CBT and trauma therapy"
  }
]
```

#### **Get Doctor Availability**
```http
GET /api/doctors/1/availability?date=2024-01-20
Authorization: Bearer {token}
```

**Response:**
```json
[
  {
    "id": 5,
    "doctorId": 1,
    "startTime": "2024-01-20T09:00:00",
    "endTime": "2024-01-20T10:00:00",
    "isBooked": false
  },
  {
    "id": 6,
    "doctorId": 1,
    "startTime": "2024-01-20T10:00:00",
    "endTime": "2024-01-20T11:00:00",
    "isBooked": true
  }
]
```

#### **Add Availability Slot (Doctor Only)**
```http
POST /api/doctors/availability
Authorization: Bearer {doctor_token}
Content-Type: application/json

{
  "startTime": "2024-01-25T14:00:00",
  "endTime": "2024-01-25T15:00:00"
}
```

### Appointment Endpoints

#### **Book Appointment**
```http
POST /api/appointments
Authorization: Bearer {patient_token}
Content-Type: application/json

{
  "doctorId": 1,
  "availabilityId": 5,
  "notes": "First time consultation"
}
```

**Response:**
```json
{
  "id": 10,
  "patientId": 3,
  "doctorId": 1,
  "appointmentDateTime": "2024-01-20T09:00:00",
  "status": "PENDING",
  "fee": 150.00,
  "createdAt": "2024-01-15T11:00:00"
}
```

#### **Get My Appointments (Patient)**
```http
GET /api/appointments/mine
Authorization: Bearer {patient_token}
```

#### **Get Doctor's Appointments (Doctor)**
```http
GET /api/appointments/doctor/me
Authorization: Bearer {doctor_token}
```

#### **Confirm Appointment (Doctor Only)**
```http
PUT /api/appointments/10/confirm
Authorization: Bearer {doctor_token}
```

**Response:**
```json
{
  "id": 10,
  "status": "CONFIRMED",
  "confirmedAt": "2024-01-15T11:30:00"
}
```

#### **Cancel Appointment (Patient)**
```http
DELETE /api/appointments/10/cancel
Authorization: Bearer {patient_token}
Content-Type: application/json

{
  "reason": "Schedule conflict"
}
```

**Response:**
```json
{
  "appointmentId": 10,
  "hoursBeforeAppointment": 120,
  "penaltyType": "NO_PENALTY",
  "penaltyAmount": 0.00,
  "appointmentFee": 150.00,
  "canCancelFree": true,
  "message": "Appointment cancelled successfully with no penalty"
}
```

**Late Cancellation Response (< 24 hours):**
```json
{
  "appointmentId": 11,
  "hoursBeforeAppointment": 8,
  "penaltyType": "FULL_FEE",
  "penaltyAmount": 150.00,
  "appointmentFee": 150.00,
  "canCancelFree": false,
  "penaltyId": 5,
  "message": "Cancellation penalty applied. Please complete payment.",
  "paymentDueDate": "2024-01-30T23:59:59"
}
```

### Payment Endpoints

#### **Get My Penalties**
```http
GET /api/payments/penalties/mine
Authorization: Bearer {patient_token}
```

**Response:**
```json
[
  {
    "id": 5,
    "appointmentId": 11,
    "amount": 150.00,
    "penaltyType": "FULL_FEE",
    "status": "PENDING",
    "createdAt": "2024-01-19T14:00:00",
    "dueDate": "2024-01-30T23:59:59"
  }
]
```

#### **Pay Penalty**
```http
POST /api/payments/penalties/5/pay
Authorization: Bearer {patient_token}
Content-Type: application/json

{
  "paymentMethod": "CARD",
  "cardToken": "tok_visa_4242"
}
```

---

## 💼 Business Logic

### Cancellation Policy Rules

| Time Before Appointment | Penalty | Description |
|------------------------|---------|-------------|
| **≥ 24 hours** | ❌ **NO_PENALTY** (0%) | Free cancellation |
| **12-24 hours** | ⚠️ **PARTIAL_FEE** (50%) | Half of consultation fee |
| **< 12 hours** | 🚫 **FULL_FEE** (100%) | Full consultation fee |

### Calculation Examples

#### Example 1: Early Cancellation (No Penalty)
```
Appointment: 2024-01-20 10:00 AM
Cancelled: 2024-01-18 09:00 AM
Hours Before: 49 hours
Consultation Fee: $150
Penalty: $0 (NO_PENALTY)
```

#### Example 2: Late Cancellation (Partial Penalty)
```
Appointment: 2024-01-20 10:00 AM
Cancelled: 2024-01-19 11:00 PM
Hours Before: 11 hours
Consultation Fee: $150
Penalty: $75 (PARTIAL_FEE - 50%)
```

#### Example 3: Very Late Cancellation (Full Penalty)
```
Appointment: 2024-01-20 10:00 AM
Cancelled: 2024-01-20 02:00 AM
Hours Before: 8 hours
Consultation Fee: $150
Penalty: $150 (FULL_FEE - 100%)
```

### Appointment Status Lifecycle

```
PENDING → CONFIRMED → COMPLETED
   ↓           ↓
CANCELLED  CANCELLED
   ↓
NO_SHOW (if patient doesn't attend)
```

### Business Rules

1. **Booking Rules:**
   - Patient can only book available (non-booked) slots
   - Cannot book appointments in the past
   - Cannot double-book the same time slot

2. **Cancellation Rules:**
   - Only appointments with status `PENDING` or `CONFIRMED` can be cancelled
   - Completed appointments cannot be cancelled
   - Cancellation creates a `CancellationHistory` record
   - Penalty is calculated immediately upon cancellation

3. **Payment Rules:**
   - Penalties must be paid within 14 days
   - Unpaid penalties may restrict future bookings
   - Refunds are processed for doctor-initiated cancellations

4. **Doctor Rules:**
   - Doctors can only manage their own availability
   - Doctors can cancel appointments (patient gets full refund)
   - Doctors must confirm appointments within 48 hours

---

## 🔐 Security

### JWT Token Structure

```json
{
  "sub": "john_doe",
  "userId": 3,
  "role": "PATIENT",
  "iat": 1705320000,
  "exp": 1705323600
}
```

### Role-Based Access Control (RBAC)

| Endpoint | PATIENT | DOCTOR | ADMIN |
|----------|---------|--------|-------|
| POST /auth/register | ✅ | ✅ | ✅ |
| POST /auth/login | ✅ | ✅ | ✅ |
| GET /api/patients/me | ✅ | ❌ | ✅ |
| GET /api/doctors | ✅ | ✅ | ✅ |
| POST /api/appointments | ✅ | ❌ | ✅ |
| PUT /api/appointments/*/confirm | ❌ | ✅ | ✅ |
| DELETE /api/appointments/*/cancel | ✅ | ❌ | ✅ |
| POST /api/doctors/availability | ❌ | ✅ | ✅ |
| GET /api/payments/penalties/mine | ✅ | ❌ | ✅ |

### Security Best Practices

1. **Password Requirements:**
   - Minimum 8 characters
   - At least 1 uppercase letter
   - At least 1 lowercase letter
   - At least 1 number
   - At least 1 special character

2. **Token Security:**
   - Access tokens expire after 1 hour
   - Refresh tokens expire after 7 days
   - Tokens are signed with HS256 algorithm
   - Secret key stored in environment variables

3. **API Security:**
   - All endpoints (except /auth/*) require JWT
   - Rate limiting: 100 requests/minute per IP
   - CORS configured for specific origins only

---

## 🚀 Deployment

### Environment Variables

Create `.env` file in each service:

```bash
# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=auth_db
DB_USERNAME=postgres
DB_PASSWORD=postgres

# JWT
JWT_SECRET=your-256-bit-secret-key-here
JWT_EXPIRATION=3600000  # 1 hour in ms

# Eureka
EUREKA_SERVER=http://localhost:8761/eureka

# RabbitMQ
RABBITMQ_HOST=localhost
RABBITMQ_PORT=5672
RABBITMQ_USERNAME=guest
RABBITMQ_PASSWORD=guest

# Email (for notifications)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=your-email@gmail.com
SMTP_PASSWORD=your-app-password

# SMS (Twilio - optional)
TWILIO_ACCOUNT_SID=your-account-sid
TWILIO_AUTH_TOKEN=your-auth-token
TWILIO_PHONE_NUMBER=+1234567890
```

### Docker Production Build

```bash
# Build all services
mvn clean package -DskipTests

# Build Docker images
docker-compose -f docker-compose-prod.yml build

# Push to registry
docker-compose -f docker-compose-prod.yml push

# Deploy
docker-compose -f docker-compose-prod.yml up -d
```

### Kubernetes Deployment (Optional)

```bash
# Apply all manifests
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmaps/
kubectl apply -f k8s/secrets/
kubectl apply -f k8s/deployments/
kubectl apply -f k8s/services/
kubectl apply -f k8s/ingress.yaml

# Check status
kubectl get pods -n psychiatric-system
```

---

## 📊 Monitoring

### Health Checks

```bash
# Check all services via Actuator
curl http://localhost:8080/actuator/health
curl http://localhost:8081/actuator/health
curl http://localhost:8082/actuator/health
# ... etc
```

### Metrics Endpoints

```bash
# Prometheus metrics
curl http://localhost:8080/actuator/prometheus
```

### Logging

Logs are stored in:
```
logs/
├── gateway-service.log
├── auth-service.log
├── patient-service.log
├── doctor-service.log
├── appointment-service.log
├── payment-service.log
└── notification-service.log
```

### Database Monitoring

```bash
# Connect to any database
docker exec -it auth-db psql -U postgres -d auth_db

# Check active connections
SELECT * FROM pg_stat_activity;

# Check table sizes
SELECT 
  schemaname, 
  tablename, 
  pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;
```

---

## 🐛 Troubleshooting

### Common Issues

#### **1. Service Not Registering with Eureka**

**Problem:** Service starts but doesn't appear in Eureka dashboard

**Solution:**
```bash
# Check Eureka is running
curl http://localhost:8761

# Verify service configuration
# In application.yml:
eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
    register-with-eureka: true
    fetch-registry: true

# Restart service
mvn spring-boot:run
```

#### **2. Database Connection Failed**

**Problem:** `org.postgresql.util.PSQLException: Connection refused`

**Solution:**
```bash
# Check database is running
docker ps | grep postgres

# Check connection
psql -h localhost -p 5432 -U postgres -d auth_db

# Verify application.yml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/auth_db
    username: postgres
    password: postgres
```

#### **3. JWT Token Invalid**

**Problem:** `401 Unauthorized` error with valid token

**Solution:**
```bash
# Verify JWT secret matches across services
# Check token expiration
# Decode token at https://jwt.io

# Regenerate token
POST /auth/login
```

#### **4. RabbitMQ Connection Failed**

**Problem:** Events not being published/consumed

**Solution:**
```bash
# Check RabbitMQ is running
docker ps | grep rabbitmq

# Access management UI
http://localhost:15672

# Check queues exist
# Restart service to reconnect
```

#### **5. Port Already in Use**

**Problem:** `Port 8080 is already in use`

**Solution:**
```bash
# Find process using port
lsof -i :8080  # Mac/Linux
netstat -ano | findstr :8080  # Windows

# Kill process
kill -9 <PID>

# Or change port in application.yml
server:
  port: 8090
```

### Debug Mode

Enable debug logging in `application.yml`:

```yaml
logging:
  level:
    root: INFO
    com.psychiatric: DEBUG
    org.springframework.web: DEBUG
    org.hibernate.SQL: DEBUG
```

---

## 📞 Support & Contact

### Getting Help

- **Documentation:** [Full Docs](https://docs.clinic-system.com)
- **Issues:** [GitHub Issues](https://github.com/your-org/psychiatric-system/issues)
- **Email:** support@clinic-system.com
- **Slack:** [Join our Slack](https://slack.clinic-system.com)

### Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file.

---

## 🎯 Quick Start Summary

```bash
# 1. Clone & Navigate
git clone <repo-url>
cd psychiatric-appointment-system

# 2. Start Infrastructure
docker-compose up -d

# 3. Build Services
mvn clean install -DskipTests

# 4. Start Eureka
cd discovery-service && mvn spring-boot:run

# 5. Start All Other Services (in separate terminals)
cd auth-service && mvn spring-boot:run
cd patient-service && mvn spring-boot:run
cd doctor-service && mvn spring-boot:run
cd appointment-service && mvn spring-boot:run
cd payment-service && mvn spring-boot:run
cd notification-service && mvn spring-boot:run
cd gateway-service && mvn spring-boot:run

# 6. Test
curl http://localhost:8761  # Eureka
curl http://localhost:8080/actuator/health  # Gateway
```

---

## 📁 Project Structure

```
psychiatric-appointment-system/
│
├── pom.xml (Parent POM)
│
├── discovery-service/          # Eureka Server (8761)
├── gateway-service/            # API Gateway (8080)
├── auth-service/               # Authentication (8081)
├── patient-service/            # Patient Management (8082)
├── doctor-service/             # Doctor & Availability (8083)
├── appointment-service/        # Booking & Cancellation (8084)
├── payment-service/            # Payments & Penalties (8085)
├── notification-service/       # Email/SMS Notifications (8086)
├── common/                     # Shared DTOs & Utils
│
├── docker-compose.yml          # Development setup
├── docker-compose-prod.yml     # Production setup
└── README.md                   # This file
```

---

## 🔄 Service Ports Reference

| Service | Port | Database Port | Purpose |
|---------|------|--------------|---------|
| Eureka Discovery | 8761 | - | Service registry |
| API Gateway | 8080 | - | Entry point |
| Auth Service | 8081 | 5432 | Authentication |
| Patient Service | 8082 | 5433 | Patient management |
| Doctor Service | 8083 | 5434 | Doctor management |
| Appointment Service | 8084 | 5435 | Booking system |
| Payment Service | 8085 | 5436 | Payment & penalties |
| Notification Service | 8086 | - | Notifications |
| RabbitMQ | 5672 | - | Message broker |
| RabbitMQ Management | 15672 | - | Web UI |

---

## 📝 API Testing with Postman

### Import Collection

1. Download the Postman collection: `psychiatric-system.postman_collection.json`
2. Import into Postman
3. Set environment variables:
   - `base_url`: `http://localhost:8080`
   - `auth_token`: (will be auto-set after login)

### Test Workflow

1. **Register Patient** → Save `userId`
2. **Login** → Copy `accessToken`
3. **Get Patient Profile** → Verify data
4. **List Doctors** → Select `doctorId`
5. **Check Availability** → Select `availabilityId`
6. **Book Appointment** → Save `appointmentId`
7. **Confirm Appointment** (as Doctor)
8. **Cancel Appointment** → Check penalty calculation

---

**🎉 You're all set! Start building appointments! 🏥**

---

## 📚 Additional Resources

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Spring Cloud Documentation](https://spring.io/projects/spring-cloud)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [RabbitMQ Tutorials](https://www.rabbitmq.com/tutorials)
- [Docker Documentation](https://docs.docker.com/)
- [JWT.io](https://jwt.io/) - JWT Decoder

---

## 🎓 Learning Path

### For Beginners
1. Understand microservices architecture
2. Learn Spring Boot basics
3. Study REST API design
4. Explore Docker fundamentals

### For Intermediate
1. Service discovery with Eureka
2. API Gateway patterns
3. Event-driven architecture
4. Database per service pattern

### For Advanced
1. Distributed tracing
2. Circuit breakers (Resilience4j)
3. Kubernetes orchestration
4. Advanced security patterns

---

**Last Updated:** December 2024  
**Version:** 1.0.0  
**Maintainer:** Your Team Name
