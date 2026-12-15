# RailExpress

Passengers can search trains by route and date, compare fares and availability, and book a ticket with an automatically assigned berth. Administrators manage schedules, fares, and class capacities.

## System architecture

```mermaid
flowchart LR
    P[Passenger] --> UI[React + Vite]
    A[Administrator] --> UI
    UI -->|REST| API[Spring Boot API]
    API --> Auth[Spring Security + JWT]
    API --> Services[Application services]
    Services --> JPA[Spring Data JPA]
    JPA --> DB[(MySQL)]
```

## How a booking works

```mermaid
sequenceDiagram
    participant UI as React client
    participant API as Booking service
    participant DB as MySQL
    UI->>API: POST /api/bookings with JWT
    API->>DB: Look up passenger, train and class
    DB-->>API: Passenger, train, capacity and fare
    API->>DB: Find confirmed seats for train, class and date
    DB-->>API: Occupied seat numbers
    alt No seats left
        API-->>UI: Seat unavailable
    else Seats available
        API->>API: Pick a free seat at random
        API->>API: Calculate coach and berth, generate PNR
        API->>DB: Save confirmed booking
        DB-->>API: Saved booking
        API-->>UI: Ticket details and PNR
    end
```

Only confirmed bookings count toward occupancy. Cancelling a ticket frees its seat for the same train, class, and date.

## 🌟 Key Features

### 👤 Passenger Features
- **Authentication**: JWT-based Secure Sign Up, Login, and Protected Route Access.
- **Train Search**: Real-time search across cities (e.g., Delhi, Lucknow, Mumbai, Jaipur, Kolkata, Bengaluru) with departure/arrival timings and live class seat counts (`SL`, `3A`, `2A`, `1A`).
- **Automatic Seat Allocation**:
  - **No Clickable Seat Grid** — seats, coaches, and berth types are assigned automatically by the backend upon booking.
  - **Dynamic Berth Calculation**: Calculates exact berth types based on class patterns (`Lower`, `Middle`, `Upper`, `Side Lower`, `Side Upper`).
  - **Coach Prefix Mapping**: Auto-assigns coach prefixes (e.g., `S1-S10` for Sleeper, `B1-B10` for 3A, `A1-A5` for 2A, `H1-H2` for 1A).
- **Instant 10-Digit PNR Ticket**: Real-time generation of unique PNR and printable ticket confirmation.
- **My Bookings & Cancellation**: History tracking with status badges (`CONFIRMED` / `CANCELLED`) and instant cancellation.
- **Payment Simulator**: Fast simulated checkout supporting Credit/Debit Cards, UPI, and Net Banking options.

### 🛡️ Admin Features
- **Train Management**: Add new trains, update routes, change timings, and configure coach fares & seat capacities.
- **System Statistics**: Real-time counter metrics for Total Trains, Registered Users, and Active Bookings.

### 🔒 Concurrency & Security
- **Concurrency**: Booking creation uses a synchronized, transactional service method. Synchronization is local to one application instance.
- **Password Protection**: BCrypt salted password hashing with Spring Security filter chain.

---

## 🛠️ Technology Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React 19, Vite, React Router v7, Axios, Tailwind CSS v4, Bootstrap Icons |
| **Backend** | Java 17, Spring Boot 3.3.3, Spring Security, Spring Web, Spring Data JPA |
| **Database** | MySQL 8.0 |
| **Authentication** | JSON Web Tokens (JJWT 0.11.5) & BCrypt Password Encoder |

---

## 🗄️ Database Schema

```mermaid
erDiagram
    USERS ||--o{ BOOKINGS : makes
    TRAINS ||--o{ BOOKINGS : receives
    TRAINS ||--o{ TRAIN_CLASSES : offers
    USERS {
        bigint id PK
        string email UK
    }
    TRAINS {
        bigint id PK
        string train_number UK
    }
    TRAIN_CLASSES {
        bigint id PK
        bigint train_id FK
        string class_code
        int total_seats
    }
    BOOKINGS {
        bigint id PK
        string pnr UK
        bigint user_id FK
        bigint train_id FK
        string class_code
        date journey_date
        int seat_number
    }
```

The booking stores the class code and fare at purchase time. The service looks up capacity using the train ID and class code.

### `users`
- `id` (PK, BIGINT)
- `name` (VARCHAR)
- `email` (UNIQUE, VARCHAR)
- `password_hash` (VARCHAR)
- `role` (ENUM: `USER`, `ADMIN`)
- `created_at` (DATETIME)

### `trains`
- `id` (PK, BIGINT)
- `train_number` (UNIQUE, VARCHAR)
- `name` (VARCHAR)
- `source` (VARCHAR)
- `destination` (VARCHAR)
- `departure_time` (VARCHAR)
- `arrival_time` (VARCHAR)
- `duration` (VARCHAR)

### `train_classes`
- `id` (PK, BIGINT)
- `train_id` (FK -> trains.id)
- `class_code` (VARCHAR: `SL`, `3A`, `2A`, `1A`)
- `price` (DOUBLE)
- `total_seats` (INT)

### `bookings`
- `id` (PK, BIGINT)
- `pnr` (UNIQUE, VARCHAR)
- `user_id` (FK -> users.id)
- `train_id` (FK -> trains.id)
- `class_code` (VARCHAR)
- `journey_date` (DATE)
- `coach` (VARCHAR)
- `seat_number` (INT)
- `berth_type` (VARCHAR)
- `fare` (DOUBLE)
- `payment_id`, `order_id` (VARCHAR)
- `status` (ENUM: `CONFIRMED`, `CANCELLED`)
- `created_at` (DATETIME)

---

## 🔌 REST API Endpoints

### Auth APIs
- `POST /api/auth/signup` - Register a new user account
- `POST /api/auth/login` - Authenticate user & receive JWT token

### Train APIs
- `GET /api/trains/search?source={src}&destination={dest}&date={date}` - Search trains with live availability
- `GET /api/trains/{id}` - Get train details by ID

### Booking APIs
- `POST /api/bookings` - Create booking with backend auto seat allocation
- `GET /api/bookings/my` - Get current user's booking history
- `GET /api/bookings/{pnr}` - Get ticket details by PNR
- `DELETE /api/bookings/{id}` - Cancel ticket

### Admin APIs (Requires `ADMIN` role)
- `GET /api/admin/trains` - List all trains with full configurations
- `POST /api/admin/trains` - Add new train with coach classes
- `PUT /api/admin/trains/{id}` - Update train details
- `DELETE /api/admin/trains/{id}` - Delete train
- `GET /api/admin/stats` - System counters

---

## 🔑 Demo Account Credentials

Default seed accounts pre-populated on backend startup:

| Account Type | Email | Password | Role |
| :--- | :--- | :--- | :--- |
| **Passenger Demo** | `user@trains.com` | `user123` | `USER` |
| **Admin Demo** | `admin@trains.com` | `admin123` | `ADMIN` |

---

## 🚀 Getting Started

### 1. Prerequisites
- Java JDK 17 or Java 22
- Node.js 22.12+ (22.x) & npm
- MySQL Server 8.0 running on `localhost:3306`

### 2. Running Backend (Spring Boot)
```powershell
cd backend
$env:SPRING_DATASOURCE_USERNAME = "your_mysql_user"
$env:SPRING_DATASOURCE_PASSWORD = "your_mysql_password"
.\mvnw.cmd spring-boot:run
```
The Spring Boot backend will run at: `http://localhost:8080`

### 3. Running Frontend (React + Tailwind CSS + Vite)
```powershell
cd frontend
npm install
npm run dev
```
The Vite React app will run at: `http://localhost:5173`

---

## Git workflow

This example shows how to propose a change through a feature branch and pull request.

```mermaid
gitGraph
    commit id: "Starting point"
    branch feature
    checkout feature
    commit id: "Update booking logic"
    commit id: "Add tests"
    checkout main
    merge feature id: "Merge reviewed PR"
```

## 📄 License
This project is licensed under the MIT License - feel free to use it for portfolio demonstrations.
