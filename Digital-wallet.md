# Digital Wallet System

A secure, scalable digital wallet system with transaction processing, user management, and comprehensive security features.

## Architecture Overview

### Core Components
- **User Management**: Registration, authentication, and profile management
- **Wallet Management**: Multi-currency wallet creation and management
- **Transaction Processing**: Secure peer-to-peer transfers and transaction history
- **Security**: Encryption, fraud detection, and audit logging
- **API Layer**: RESTful API for wallet operations

### Technology Stack
- **Backend**: Node.js with Express.js
- **Database**: PostgreSQL with Redis for caching
- **Security**: JWT authentication, bcrypt encryption, rate limiting
- **Validation**: Input validation and sanitization
- **Logging**: Winston for comprehensive logging

## Features
- Multi-currency support (USD, EUR, BTC, ETH)
- Real-time transaction processing
- Secure user authentication
- Transaction history and reporting
- Balance management and limits
- Fraud detection and prevention
- Audit logging and compliance

## Getting Started

1. Install dependencies: `npm install`
2. Set up environment variables (see `.env.example`)
3. Run database migrations: `npm run migrate`
4. Start the server: `npm start`

## API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout

### Wallet Management
- `GET /api/wallets` - Get user wallets
- `POST /api/wallets` - Create new wallet
- `GET /api/wallets/:id` - Get wallet details
- `PUT /api/wallets/:id` - Update wallet settings

### Transactions
- `POST /api/transactions` - Create transaction
- `GET /api/transactions` - Get transaction history
- `GET /api/transactions/:id` - Get transaction details
- `POST /api/transactions/:id/confirm` - Confirm transaction

## Security Features
- JWT-based authentication
- Rate limiting on all endpoints
- Input validation and sanitization
- Encrypted sensitive data
- Audit logging for all operations

# Digital Wallet System - Flow Diagrams & UML Diagrams

## Table of Contents
1. [System Architecture Diagram](#system-architecture-diagram)
2. [User Registration Flow](#user-registration-flow)
3. [Authentication Flow](#authentication-flow)
4. [Transaction Processing Flow](#transaction-processing-flow)
5. [Wallet Management Flow](#wallet-management-flow)
6. [UML Class Diagram](#uml-class-diagram)
7. [UML Sequence Diagrams](#uml-sequence-diagrams)
8. [Database ER Diagram](#database-er-diagram)
9. [Security Flow Diagram](#security-flow-diagram)
10. [Deployment Architecture Diagram](#deployment-architecture-diagram)

---

## System Architecture Diagram

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web Application]
        MOBILE[Mobile App]
        API_CLIENT[API Client]
    end

    subgraph "API Gateway"
        LB[Load Balancer]
        RATE[Rate Limiter]
        AUTH[Auth Middleware]
        VALID[Validation Middleware]
    end

    subgraph "Application Layer"
        USER_SVC[User Service]
        WALLET_SVC[Wallet Service]
        TX_SVC[Transaction Service]
        SECURITY_SVC[Security Service]
    end

    subgraph "Data Layer"
        POSTGRES[(PostgreSQL)]
        REDIS[(Redis Cache)]
        AUDIT[(Audit Logs)]
    end

    subgraph "External Services"
        NOTIFICATION[Notification Service]
        ANALYTICS[Analytics Service]
        COMPLIANCE[Compliance Service]
    end

    WEB --> LB
    MOBILE --> LB
    API_CLIENT --> LB
    
    LB --> RATE
    RATE --> AUTH
    AUTH --> VALID
    
    VALID --> USER_SVC
    VALID --> WALLET_SVC
    VALID --> TX_SVC
    
    USER_SVC --> POSTGRES
    USER_SVC --> REDIS
    USER_SVC --> AUDIT
    
    WALLET_SVC --> POSTGRES
    WALLET_SVC --> REDIS
    WALLET_SVC --> AUDIT
    
    TX_SVC --> POSTGRES
    TX_SVC --> REDIS
    TX_SVC --> AUDIT
    TX_SVC --> NOTIFICATION
    TX_SVC --> ANALYTICS
    TX_SVC --> COMPLIANCE
    
    SECURITY_SVC --> POSTGRES
    SECURITY_SVC --> REDIS
    SECURITY_SVC --> AUDIT
```

---

## User Registration Flow

```mermaid
flowchart TD
    START([Start]) --> INPUT[User enters registration data]
    INPUT --> VALIDATE{Validate input}
    VALIDATE -->|Invalid| ERROR1[Return validation error]
    VALIDATE -->|Valid| CHECK_EMAIL{Check email exists}
    
    CHECK_EMAIL -->|Exists| ERROR2[Return email exists error]
    CHECK_EMAIL -->|Not exists| HASH_PASSWORD[Hash password]
    
    HASH_PASSWORD --> CREATE_USER[Create user in database]
    CREATE_USER --> CREATE_SECURITY[Create security settings]
    CREATE_SECURITY --> GENERATE_TOKEN[Generate JWT token]
    
    GENERATE_TOKEN --> CREATE_SESSION[Create session]
    CREATE_SESSION --> SEND_RESPONSE[Send success response]
    SEND_RESPONSE --> LOG[Log registration event]
    LOG --> END([End])
    
    ERROR1 --> END
    ERROR2 --> END
```

---

## Authentication Flow

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Auth
    participant DB
    participant Redis
    participant Logger

    Client->>API: POST /auth/login
    API->>Auth: Validate credentials
    Auth->>DB: Find user by email
    DB-->>Auth: User data
    
    alt User not found
        Auth-->>API: User not found
        API-->>Client: 401 Unauthorized
    else User found
        Auth->>Auth: Verify password hash
        alt Invalid password
            Auth-->>API: Invalid credentials
            API-->>Client: 401 Unauthorized
        else Valid password
            Auth->>Auth: Generate JWT token
            Auth->>Redis: Store session
            Auth->>DB: Update last login
            Auth-->>API: Success with token
            API-->>Client: 200 OK with user data & token
            Logger->>Logger: Log successful login
        end
    end
```

---

## Transaction Processing Flow

```mermaid
flowchart TD
    START([Start]) --> AUTH[Authenticate user]
    AUTH --> VALIDATE_TX{Validate transaction}
    VALIDATE_TX -->|Invalid| ERROR1[Return validation error]
    VALIDATE_TX -->|Valid| GET_WALLETS[Get source & destination wallets]
    
    GET_WALLETS --> CHECK_OWNERSHIP{Check wallet ownership}
    CHECK_OWNERSHIP -->|Not owned| ERROR2[Return access denied]
    CHECK_OWNERSHIP -->|Owned| CHECK_BALANCE{Check sufficient balance}
    
    CHECK_BALANCE -->|Insufficient| ERROR3[Return insufficient balance]
    CHECK_BALANCE -->|Sufficient| FREEZE_FUNDS[Freeze funds]
    
    FREEZE_FUNDS --> CREATE_TX[Create transaction record]
    CREATE_TX --> QUEUE_TX[Add to processing queue]
    
    QUEUE_TX --> PROCESS_TX[Process transaction]
    PROCESS_TX --> UPDATE_BALANCES[Update wallet balances]
    UPDATE_BALANCES --> UNFREEZE[Unfreeze funds]
    UNFREEZE --> CONFIRM_TX[Mark transaction as confirmed]
    
    CONFIRM_TX --> NOTIFY[Send notifications]
    NOTIFY --> LOG_TX[Log transaction]
    LOG_TX --> SEND_RESPONSE[Send success response]
    SEND_RESPONSE --> END([End])
    
    ERROR1 --> END
    ERROR2 --> END
    ERROR3 --> END
```

---

## Wallet Management Flow

```mermaid
stateDiagram-v2
    [*] --> Creating: Create wallet request
    Creating --> Validating: Validate input
    Validating --> CheckingCurrency: Check currency wallet exists
    CheckingCurrency --> Exists: Currency wallet exists
    CheckingCurrency --> GeneratingAddress: Generate wallet address
    GeneratingAddress --> CreatingRecord: Create wallet record
    CreatingRecord --> Active: Wallet created successfully
    Active --> Frozen: Freeze wallet
    Active --> Deactivating: Deactivate request
    Frozen --> Active: Unfreeze wallet
    Deactivating --> CheckingBalance: Check balance is zero
    CheckingBalance --> HasBalance: Balance > 0
    CheckingBalance --> ZeroBalance: Balance = 0
    ZeroBalance --> Inactive: Wallet deactivated
    HasBalance --> Active: Cannot deactivate
    Inactive --> [*]
    Exists --> [*]: Return error
```

---

## UML Class Diagram

```mermaid
classDiagram
    class User {
        +UUID id
        +String email
        +String passwordHash
        +String firstName
        +String lastName
        +String phone
        +Date dateOfBirth
        +Boolean isVerified
        +Boolean isActive
        +String kycStatus
        +Date createdAt
        +Date updatedAt
        +Date lastLogin
        +create(userData) User
        +authenticate(email, password) User
        +generateToken(userId) String
        +updateProfile(userId, data) User
        +updatePassword(userId, current, new) Boolean
    }

    class Wallet {
        +UUID id
        +UUID userId
        +String currency
        +Decimal balance
        +Decimal frozenBalance
        +Boolean isActive
        +String walletAddress
        +Date createdAt
        +Date updatedAt
        +create(userId, currency) Wallet
        +findById(walletId) Wallet
        +findByUserId(userId) Wallet[]
        +getBalance(walletId) Balance
        +updateBalance(walletId, amount, type) Balance
        +freezeBalance(walletId, amount) Boolean
        +unfreezeBalance(walletId, amount) Boolean
    }

    class Transaction {
        +UUID id
        +UUID fromWalletId
        +UUID toWalletId
        +Decimal amount
        +String currency
        +Decimal fee
        +String status
        +String transactionType
        +String description
        +String referenceId
        +String externalTransactionId
        +Date createdAt
        +Date confirmedAt
        +Object metadata
        +create(data) Transaction
        +confirmTransaction(transactionId) Transaction
        +cancelTransaction(transactionId, reason) Transaction
        +findById(transactionId) Transaction
        +findByUserId(userId, options) Transaction[]
    }

    class SecuritySettings {
        +UUID id
        +UUID userId
        +Boolean twoFactorEnabled
        +String twoFactorSecret
        +Decimal dailyTransactionLimit
        +Decimal monthlyTransactionLimit
        +Decimal requireVerificationForAmount
        +Date createdAt
        +Date updatedAt
    }

    class UserSession {
        +UUID id
        +UUID userId
        +String sessionToken
        +String ipAddress
        +String userAgent
        +Boolean isActive
        +Date expiresAt
        +Date createdAt
    }

    class AuditLog {
        +UUID id
        +UUID userId
        +String action
        +String resourceType
        +UUID resourceId
        +Object oldValues
        +Object newValues
        +String ipAddress
        +String userAgent
        +Date timestamp
    }

    User "1" --> "*" Wallet : owns
    User "1" --> "1" SecuritySettings : has
    User "1" --> "*" UserSession : has
    User "1" --> "*" AuditLog : generates
    Wallet "1" --> "*" Transaction : source
    Wallet "1" --> "*" Transaction : destination
    Transaction "1" --> "*" AuditLog : generates
```

---

## UML Sequence Diagrams

### User Registration Sequence

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant UserService
    participant Database
    participant Redis
    participant Logger
    participant SecurityService

    Client->>API: POST /auth/register
    API->>API: Validate input
    API->>UserService: createUser(userData)
    
    UserService->>Database: Check email exists
    Database-->>UserService: Email status
    
    alt Email exists
        UserService-->>API: Email exists error
        API-->>Client: 409 Conflict
    else Email available
        UserService->>SecurityService: hashPassword(password)
        SecurityService-->>UserService: Hashed password
        UserService->>Database: Create user record
        Database-->>UserService: User created
        UserService->>Database: Create security settings
        UserService->>SecurityService: generateToken(userId)
        SecurityService-->>UserService: JWT token
        UserService->>Redis: createSession(userId, token)
        UserService-->>API: Success with user & token
        API->>Logger: Log registration
        API-->>Client: 201 Created with user data & token
    end
```

### Transaction Processing Sequence

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant TransactionService
    participant WalletService
    participant Database
    participant Redis
    participant NotificationService
    participant AuditService

    Client->>API: POST /api/transactions/transfer
    API->>API: Authenticate & validate
    API->>TransactionService: createTransaction(txData)
    
    TransactionService->>WalletService: validateWallets(fromId, toId)
    WalletService->>Database: Get wallet details
    Database-->>WalletService: Wallet data
    WalletService-->>TransactionService: Validation result
    
    alt Validation fails
        TransactionService-->>API: Validation error
        API-->>Client: 400 Bad Request
    else Validation succeeds
        TransactionService->>WalletService: freezeBalance(walletId, amount)
        WalletService->>Database: Update frozen balance
        Database-->>WalletService: Balance frozen
        WalletService-->>TransactionService: Freeze confirmed
        
        TransactionService->>Database: Create transaction record
        Database-->>TransactionService: Transaction created
        
        TransactionService->>TransactionService: processTransaction(transactionId)
        TransactionService->>WalletService: updateBalance(fromId, amount, 'subtract')
        WalletService->>Database: Update source balance
        Database-->>WalletService: Balance updated
        
        TransactionService->>WalletService: updateBalance(toId, amount, 'add')
        WalletService->>Database: Update destination balance
        Database-->>WalletService: Balance updated
        
        TransactionService->>WalletService: unfreezeBalance(fromId, amount)
        WalletService->>Database: Unfreeze funds
        Database-->>WalletService: Funds unfrozen
        
        TransactionService->>Database: Mark transaction as confirmed
        TransactionService->>AuditService: logTransaction(transaction)
        TransactionService->>NotificationService: sendNotifications(transaction)
        TransactionService-->>API: Transaction confirmed
        API-->>Client: 201 Created with transaction details
    end
```

---

## Database ER Diagram

```mermaid
graph TB
    subgraph "Users Table"
        USERS[USERS<br/>id: uuid<br/>email: varchar<br/>password_hash: varchar<br/>first_name: varchar<br/>last_name: varchar<br/>phone: varchar<br/>date_of_birth: date<br/>is_verified: boolean<br/>is_active: boolean<br/>kyc_status: varchar<br/>created_at: timestamp<br/>updated_at: timestamp<br/>last_login: timestamp]
    end

    subgraph "Wallets Table"
        WALLETS[WALLETS<br/>id: uuid<br/>user_id: uuid<br/>currency: varchar<br/>balance: decimal<br/>frozen_balance: decimal<br/>is_active: boolean<br/>wallet_address: varchar<br/>created_at: timestamp<br/>updated_at: timestamp]
    end

    subgraph "Transactions Table"
        TRANSACTIONS[TRANSACTIONS<br/>id: uuid<br/>from_wallet_id: uuid<br/>to_wallet_id: uuid<br/>amount: decimal<br/>currency: varchar<br/>fee: decimal<br/>status: varchar<br/>transaction_type: varchar<br/>description: text<br/>reference_id: varchar<br/>external_transaction_id: varchar<br/>created_at: timestamp<br/>confirmed_at: timestamp<br/>metadata: jsonb]
    end

    subgraph "Transaction History Table"
        TRANSACTION_HISTORY[TRANSACTION_HISTORY<br/>id: uuid<br/>transaction_id: uuid<br/>status: varchar<br/>timestamp: timestamp<br/>notes: text<br/>created_by: uuid]
    end

    subgraph "User Sessions Table"
        USER_SESSIONS[USER_SESSIONS<br/>id: uuid<br/>user_id: uuid<br/>session_token: varchar<br/>ip_address: inet<br/>user_agent: text<br/>is_active: boolean<br/>expires_at: timestamp<br/>created_at: timestamp]
    end

    subgraph "Security Settings Table"
        SECURITY_SETTINGS[SECURITY_SETTINGS<br/>id: uuid<br/>user_id: uuid<br/>two_factor_enabled: boolean<br/>two_factor_secret: varchar<br/>daily_transaction_limit: decimal<br/>monthly_transaction_limit: decimal<br/>require_verification_for_amount: decimal<br/>created_at: timestamp<br/>updated_at: timestamp]
    end

    subgraph "Audit Logs Table"
        AUDIT_LOGS[AUDIT_LOGS<br/>id: uuid<br/>user_id: uuid<br/>action: varchar<br/>resource_type: varchar<br/>resource_id: uuid<br/>old_values: jsonb<br/>new_values: jsonb<br/>ip_address: inet<br/>user_agent: text<br/>timestamp: timestamp]
    end

    USERS -->|1 to many| WALLETS
    USERS -->|1 to 1| SECURITY_SETTINGS
    USERS -->|1 to many| USER_SESSIONS
    USERS -->|1 to many| AUDIT_LOGS
    USERS -->|1 to many| TRANSACTION_HISTORY
    WALLETS -->|1 to many| TRANSACTIONS
    TRANSACTIONS -->|1 to many| TRANSACTION_HISTORY
```

---

## Security Flow Diagram

```mermaid
flowchart TD
    START([Request Received]) --> RATE_LIMIT{Rate Limit Check}
    RATE_LIMIT -->|Exceeded| BLOCK[Block Request]
    RATE_LIMIT -->|Allowed| INPUT_SANITIZE[Input Sanitization]
    
    INPUT_SANITIZE --> VALIDATE[Input Validation]
    VALIDATE -->|Invalid| ERROR1[Return Validation Error]
    VALIDATE -->|Valid| AUTH_CHECK{Authentication Required?}
    
    AUTH_CHECK -->|No| PROCESS[Process Request]
    AUTH_CHECK -->|Yes| VERIFY_TOKEN[Verify JWT Token]
    
    VERIFY_TOKEN -->|Invalid| ERROR2[Return Auth Error]
    VERIFY_TOKEN -->|Valid| CHECK_SESSION{Check Session Validity}
    
    CHECK_SESSION -->|Invalid| ERROR3[Return Session Error]
    CHECK_SESSION -->|Valid| SUSPICIOUS{Suspicious Activity?}
    
    SUSPICIOUS -->|Yes| LOG_SUSPICIOUS[Log Suspicious Activity]
    SUSPICIOUS -->|No| AUTHORIZATION[Authorization Check]
    
    AUTHORIZATION -->|Denied| ERROR4[Return Authorization Error]
    AUTHORIZATION -->|Allowed| BUSINESS_LOGIC[Execute Business Logic]
    
    BUSINESS_LOGIC --> AUDIT[Create Audit Log]
    AUDIT --> RESPONSE[Send Response]
    RESPONSE --> LOG_REQUEST[Log Request]
    LOG_REQUEST --> END([End])
    
    BLOCK --> END
    ERROR1 --> END
    ERROR2 --> END
    ERROR3 --> END
    ERROR4 --> END
    LOG_SUSPICIOUS --> AUTHORIZATION
```

---

## Deployment Architecture Diagram

```mermaid
graph TB
    subgraph "Internet"
        USERS[End Users]
    end

    subgraph "CDN & Load Balancer"
        CDN[CloudFlare CDN]
        LB[Application Load Balancer]
    end

    subgraph "Kubernetes Cluster"
        subgraph "API Pods"
            API1[API Pod 1]
            API2[API Pod 2]
            API3[API Pod 3]
        end

        subgraph "Service Mesh"
            ISTIO[Istio Service Mesh]
        end

        subgraph "Monitoring"
            PROMETHEUS[Prometheus]
            GRAFANA[Grafana]
            JAEGER[Jaeger Tracing]
        end
    end

    subgraph "Database Cluster"
        subgraph "PostgreSQL"
            PG_MASTER[(Primary DB)]
            PG_REPLICA1[(Replica 1)]
            PG_REPLICA2[(Replica 2)]
        end

        subgraph "Redis Cluster"
            REDIS_MASTER[(Redis Master)]
            REDIS_SLAVE1[(Redis Slave 1)]
            REDIS_SLAVE2[(Redis Slave 2)]
        end
    end

    subgraph "External Services"
        S3[Object Storage]
        SES[Email Service]
        WEBHOOK[Webhook Service]
    end

    subgraph "Security & Compliance"
        WAF[Web Application Firewall]
        DDoS[DDoS Protection]
        COMPLIANCE[Compliance Monitoring]
    end

    USERS --> CDN
    CDN --> LB
    LB --> WAF
    WAF --> DDoS
    DDoS --> API1
    DDoS --> API2
    DDoS --> API3

    API1 --> ISTIO
    API2 --> ISTIO
    API3 --> ISTIO

    ISTIO --> PG_MASTER
    ISTIO --> PG_REPLICA1
    ISTIO --> PG_REPLICA2
    ISTIO --> REDIS_MASTER
    ISTIO --> REDIS_SLAVE1
    ISTIO --> REDIS_SLAVE2

    ISTIO --> S3
    ISTIO --> SES
    ISTIO --> WEBHOOK

    API1 --> PROMETHEUS
    API2 --> PROMETHEUS
    API3 --> PROMETHEUS
    PROMETHEUS --> GRAFANA
    ISTIO --> JAEGER

    COMPLIANCE --> PG_MASTER
    COMPLIANCE --> REDIS_MASTER
```

---

## Microservices Communication Diagram

```mermaid
graph LR
    subgraph "API Gateway"
        GATEWAY[API Gateway]
    end

    subgraph "Core Services"
        USER_SVC[User Service]
        WALLET_SVC[Wallet Service]
        TX_SVC[Transaction Service]
        AUTH_SVC[Auth Service]
    end

    subgraph "Support Services"
        NOTIFICATION_SVC[Notification Service]
        AUDIT_SVC[Audit Service]
        ANALYTICS_SVC[Analytics Service]
        COMPLIANCE_SVC[Compliance Service]
    end

    subgraph "Data Stores"
        USER_DB[(User DB)]
        WALLET_DB[(Wallet DB)]
        TX_DB[(Transaction DB)]
        CACHE[(Redis Cache)]
        EVENT_STORE[(Event Store)]
    end

    GATEWAY --> USER_SVC
    GATEWAY --> WALLET_SVC
    GATEWAY --> TX_SVC
    GATEWAY --> AUTH_SVC

    USER_SVC --> USER_DB
    USER_SVC --> CACHE
    USER_SVC --> AUDIT_SVC

    WALLET_SVC --> WALLET_DB
    WALLET_SVC --> CACHE
    WALLET_SVC --> AUDIT_SVC

    TX_SVC --> TX_DB
    TX_SVC --> CACHE
    TX_SVC --> NOTIFICATION_SVC
    TX_SVC --> ANALYTICS_SVC
    TX_SVC --> COMPLIANCE_SVC
    TX_SVC --> AUDIT_SVC

    AUTH_SVC --> USER_DB
    AUTH_SVC --> CACHE
    AUTH_SVC --> AUDIT_SVC

    NOTIFICATION_SVC --> EVENT_STORE
    AUDIT_SVC --> EVENT_STORE
    ANALYTICS_SVC --> EVENT_STORE
    COMPLIANCE_SVC --> EVENT_STORE
```

---

## State Management Diagram

```mermaid
stateDiagram-v2
    [*] --> Pending: Transaction Created
    Pending --> Processing: Start Processing
    Processing --> Validating: Validate Transaction
    Validating --> Frozen: Freeze Funds
    Validating --> Failed: Validation Failed
    
    Frozen --> Updating: Update Balances
    Updating --> Confirmed: Success
    Updating --> Failed: Balance Update Failed
    
    Failed --> Retrying: Retry Attempt
    Retrying --> Processing: Retry
    Retrying --> Cancelled: Max Retries
    
    Pending --> Cancelled: User Cancelled
    Frozen --> Cancelled: User Cancelled
    
    Confirmed --> [*]
    Cancelled --> [*]
    Failed --> [*]
```

---

## Data Flow Diagram

```mermaid
flowchart LR
    USER[User Request] --> API[API Layer]
    API --> AUTH[Authentication]
    AUTH --> VALID[Validation]
    VALID --> BUSINESS[Business Logic]
    
    BUSINESS --> DB[(Database)]
    BUSINESS --> CACHE[(Cache)]
    BUSINESS --> QUEUE[Message Queue]
    
    QUEUE --> WORKER[Background Worker]
    WORKER --> DB
    WORKER --> NOTIFICATION[Notification Service]
    
    BUSINESS --> AUDIT[Audit Logging]
    BUSINESS --> RESPONSE[Response]
    
    RESPONSE --> USER
```

This comprehensive set of diagrams provides visual representations of the digital wallet system's architecture, flows, and interactions, making it easier to understand the system design and implementation details.

# Digital Wallet System - Low Level Design Document

## Table of Contents
1. [System Overview](#system-overview)
2. [Component Architecture](#component-architecture)
3. [Database Design](#database-design)
4. [API Design](#api-design)
5. [Security Design](#security-design)
6. [Transaction Flow](#transaction-flow)
7. [Error Handling](#error-handling)
8. [Performance Considerations](#performance-considerations)
9. [Monitoring & Logging](#monitoring--logging)
10. [Deployment Architecture](#deployment-architecture)

---

## System Overview

### Purpose
The digital wallet system provides secure, scalable financial transaction processing with multi-currency support, real-time balance management, and comprehensive security features.

### Key Requirements
- **Security**: End-to-end encryption, fraud detection, audit compliance
- **Scalability**: Handle 10,000+ concurrent users, 1000+ TPS
- **Availability**: 99.9% uptime with graceful degradation
- **Consistency**: ACID compliance for financial transactions
- **Performance**: <100ms response time for API calls

---

## Component Architecture

### 1. API Layer (Express.js)
```
┌─────────────────────────────────────────────────────────────┐
│                    API Gateway                              │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ Auth Routes │  │Wallet Routes│  │Transaction Routes   │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ Rate Limit  │  │ Validation  │  │ Authentication      │  │
│  │ Middleware  │  │ Middleware  │  │ Middleware          │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 2. Business Logic Layer
```
┌─────────────────────────────────────────────────────────────┐
│                Business Logic Layer                         │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ User Model  │  │Wallet Model │  │Transaction Model    │  │
│  │             │  │             │  │                     │  │
│  │ - Register  │  │ - Create    │  │ - Transfer          │  │
│  │ - Login     │  │ - Balance   │  │ - Deposit           │  │
│  │ - Profile   │  │ - Freeze    │  │ - Withdrawal        │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ Validation  │  │ Security    │  │ Audit Logging       │  │
│  │ Service     │  │ Service     │  │ Service             │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 3. Data Access Layer
```
┌─────────────────────────────────────────────────────────────┐
│                Data Access Layer                            │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ PostgreSQL  │  │ Redis Cache │  │ Connection Pool     │  │
│  │ Primary DB  │  │ Session     │  │ Management          │  │
│  │             │  │ Storage     │  │                     │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## Database Design

### 1. Schema Design
```sql
-- Users Table
users (
    id UUID PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    phone VARCHAR(20),
    date_of_birth DATE,
    is_verified BOOLEAN DEFAULT FALSE,
    is_active BOOLEAN DEFAULT TRUE,
    kyc_status VARCHAR(20) DEFAULT 'pending',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP WITH TIME ZONE
);

-- Wallets Table
wallets (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id),
    currency VARCHAR(10) NOT NULL CHECK (currency IN ('USD', 'EUR', 'BTC', 'ETH')),
    balance DECIMAL(20, 8) NOT NULL DEFAULT 0.00,
    frozen_balance DECIMAL(20, 8) NOT NULL DEFAULT 0.00,
    is_active BOOLEAN DEFAULT TRUE,
    wallet_address VARCHAR(255) UNIQUE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Transactions Table
transactions (
    id UUID PRIMARY KEY,
    from_wallet_id UUID REFERENCES wallets(id),
    to_wallet_id UUID REFERENCES wallets(id),
    amount DECIMAL(20, 8) NOT NULL,
    currency VARCHAR(10) NOT NULL,
    fee DECIMAL(20, 8) NOT NULL DEFAULT 0.00,
    status VARCHAR(20) NOT NULL DEFAULT 'pending',
    transaction_type VARCHAR(20) NOT NULL,
    description TEXT,
    reference_id VARCHAR(255) UNIQUE,
    external_transaction_id VARCHAR(255),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    confirmed_at TIMESTAMP WITH TIME ZONE,
    metadata JSONB
);
```

### 2. Indexing Strategy
```sql
-- Performance Indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_wallets_user_id ON wallets(user_id);
CREATE INDEX idx_wallets_currency ON wallets(currency);
CREATE INDEX idx_transactions_from_wallet ON transactions(from_wallet_id);
CREATE INDEX idx_transactions_to_wallet ON transactions(to_wallet_id);
CREATE INDEX idx_transactions_status ON transactions(status);
CREATE INDEX idx_transactions_created_at ON transactions(created_at);

-- Composite Indexes for Common Queries
CREATE INDEX idx_wallets_user_currency ON wallets(user_id, currency);
CREATE INDEX idx_transactions_user_status ON transactions(from_wallet_id, status);
```

### 3. Data Constraints
```sql
-- Business Logic Constraints
ALTER TABLE wallets ADD CONSTRAINT check_balance_non_negative 
    CHECK (balance >= 0);

ALTER TABLE wallets ADD CONSTRAINT check_frozen_balance_non_negative 
    CHECK (frozen_balance >= 0);

ALTER TABLE transactions ADD CONSTRAINT check_amount_positive 
    CHECK (amount > 0);

ALTER TABLE transactions ADD CONSTRAINT check_fee_non_negative 
    CHECK (fee >= 0);
```

---

## API Design

### 1. Authentication Flow
```
Client Request → Rate Limit → Input Validation → 
Password Hash Check → JWT Generation → Session Creation →
Response with Token
```

### 2. Transaction Flow
```
Client Request → Auth Check → Validation → 
Balance Freeze → Transaction Record → 
Queue Processing → Balance Update → 
Transaction Confirmation → Response
```

### 3. API Endpoint Specifications

#### Authentication Endpoints
```javascript
POST /api/auth/register
Request: {
  email: string,
  password: string,
  firstName: string,
  lastName: string,
  phone?: string,
  dateOfBirth?: string
}
Response: {
  user: UserProfile,
  token: string
}

POST /api/auth/login
Request: {
  email: string,
  password: string
}
Response: {
  user: UserProfile,
  token: string
}
```

#### Wallet Endpoints
```javascript
GET /api/wallets
Response: {
  wallets: Wallet[],
  stats: WalletStats
}

POST /api/wallets
Request: {
  currency: 'USD' | 'EUR' | 'BTC' | 'ETH'
}
Response: {
  wallet: Wallet
}
```

#### Transaction Endpoints
```javascript
POST /api/transactions/transfer
Request: {
  toWalletAddress: string,
  amount: number,
  currency: string,
  description?: string
}
Response: {
  transaction: Transaction
}
```

---

## Security Design

### 1. Authentication & Authorization
```javascript
// JWT Token Structure
{
  "userId": "uuid",
  "iat": 1234567890,
  "exp": 1234567890,
  "iss": "digital-wallet"
}

// Session Management
- Redis-based session storage
- Token blacklisting on logout
- Automatic session expiration
- Multi-device session tracking
```

### 2. Password Security
```javascript
// Password Hashing Algorithm
const saltRounds = 12;
const hash = await bcrypt.hash(password, saltRounds);

// Password Validation Rules
- Minimum 8 characters
- At least 1 uppercase letter
- At least 1 lowercase letter
- At least 1 number
- At least 1 special character
```

### 3. Rate Limiting Strategy
```javascript
// Rate Limit Configuration
const rateLimits = {
  auth: { windowMs: 15 * 60 * 1000, max: 5 },      // 5 attempts per 15min
  general: { windowMs: 15 * 60 * 1000, max: 100 }, // 100 requests per 15min
  transactions: { windowMs: 60 * 1000, max: 10 },   // 10 transactions per minute
  walletCreation: { windowMs: 60 * 60 * 1000, max: 3 } // 3 wallets per hour
};
```

### 4. Input Validation
```javascript
// Validation Schema Example
const transactionSchema = Joi.object({
  toWalletAddress: Joi.string().pattern(/^WLT[A-F0-9]{36}$/).required(),
  amount: Joi.number().positive().precision(8).required(),
  currency: Joi.string().valid('USD', 'EUR', 'BTC', 'ETH').required(),
  description: Joi.string().max(255).optional()
});
```

---

## Transaction Flow

### 1. Transfer Transaction Flow
```
1. Client initiates transfer request
2. API validates input and authentication
3. System validates wallet ownership and currency
4. Check available balance (balance - frozen_balance)
5. Freeze funds: frozen_balance += amount + fee
6. Create transaction record with 'pending' status
7. Add to transaction processing queue
8. Process transaction:
   - Deduct from source wallet
   - Add to destination wallet
   - Unfreeze funds
9. Update transaction status to 'confirmed'
10. Send confirmation to client
```

### 2. Transaction States
```
pending → confirmed
pending → failed
pending → cancelled
```

### 3. Balance Management
```javascript
// Atomic Balance Update
async function updateBalance(walletId, amount, type) {
  return await db.transaction(async (client) => {
    // Lock wallet row
    const wallet = await client.query(
      'SELECT balance, frozen_balance FROM wallets WHERE id = $1 FOR UPDATE',
      [walletId]
    );
    
    // Calculate new balance
    const newBalance = type === 'add' 
      ? wallet.balance + amount 
      : wallet.balance - amount;
    
    // Validate balance constraints
    if (newBalance < 0) throw new Error('Insufficient balance');
    
    // Update balance
    await client.query(
      'UPDATE wallets SET balance = $1 WHERE id = $2',
      [newBalance, walletId]
    );
    
    return newBalance;
  });
}
```

---

## Error Handling

### 1. Error Classification
```javascript
// Error Types
const ErrorTypes = {
  VALIDATION_ERROR: 'VALIDATION_ERROR',
  AUTHENTICATION_ERROR: 'AUTHENTICATION_ERROR',
  AUTHORIZATION_ERROR: 'AUTHORIZATION_ERROR',
  BUSINESS_LOGIC_ERROR: 'BUSINESS_LOGIC_ERROR',
  SYSTEM_ERROR: 'SYSTEM_ERROR',
  RATE_LIMIT_ERROR: 'RATE_LIMIT_ERROR'
};
```

### 2. Error Response Format
```javascript
{
  "error": "Error Type",
  "message": "Human readable error message",
  "details": [
    {
      "field": "field_name",
      "message": "Specific field error"
    }
  ],
  "timestamp": "2023-01-01T00:00:00.000Z",
  "path": "/api/endpoint"
}
```

### 3. Error Handling Strategy
```javascript
// Global Error Handler
app.use((error, req, res, next) => {
  logger.error('Unhandled error:', {
    error: error.message,
    stack: error.stack,
    path: req.path,
    method: req.method,
    ip: req.ip,
    userId: req.user?.id
  });

  const isDevelopment = process.env.NODE_ENV === 'development';
  
  res.status(error.status || 500).json({
    error: error.type || 'INTERNAL_SERVER_ERROR',
    message: isDevelopment ? error.message : 'An unexpected error occurred',
    ...(isDevelopment && { stack: error.stack })
  });
});
```

---

## Performance Considerations

### 1. Database Optimization
```sql
-- Connection Pool Configuration
max: 20 connections
idleTimeoutMillis: 30000
connectionTimeoutMillis: 2000

-- Query Optimization
- Use indexed columns in WHERE clauses
- Implement pagination for large result sets
- Use prepared statements for repeated queries
- Implement read replicas for reporting queries
```

### 2. Caching Strategy
```javascript
// Redis Caching Layers
const cacheStrategy = {
  userSessions: { ttl: 86400 },      // 24 hours
  userProfiles: { ttl: 3600 },       // 1 hour
  walletBalances: { ttl: 60 },       // 1 minute
  transactionHistory: { ttl: 300 }   // 5 minutes
};

// Cache Invalidation
- Invalidate cache on data updates
- Implement cache warming for frequently accessed data
- Use cache tags for related data invalidation
```

### 3. API Performance
```javascript
// Response Time Optimization
- Implement request/response compression
- Use CDN for static assets
- Implement API response caching where appropriate
- Use connection keep-alive
- Implement request batching for bulk operations
```

---

## Monitoring & Logging

### 1. Logging Strategy
```javascript
// Log Levels
const logLevels = {
  error: 'System errors and exceptions',
  warn: 'Security events and performance issues',
  info: 'Business events and user actions',
  debug: 'Detailed execution information'
};

// Log Format
{
  "timestamp": "2023-01-01T00:00:00.000Z",
  "level": "info",
  "message": "User logged in successfully",
  "userId": "uuid",
  "ip": "192.168.1.1",
  "userAgent": "Mozilla/5.0...",
  "duration": "150ms"
}
```

### 2. Metrics Collection
```javascript
// Key Performance Indicators
const metrics = {
  apiResponseTime: 'API endpoint response times',
  transactionVolume: 'Number of transactions per period',
  errorRate: 'Percentage of failed requests',
  activeUsers: 'Number of concurrent active users',
  systemResources: 'CPU, memory, disk usage'
};
```

### 3. Health Monitoring
```javascript
// Health Check Endpoints
GET /health - Basic system health
GET /health/db - Database connectivity
GET /health/redis - Redis connectivity
GET /health/detailed - Comprehensive system status
```

---

## Deployment Architecture

### 1. Container Architecture
```dockerfile
# Multi-stage Docker Build
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

FROM node:18-alpine AS runtime
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY src ./src
EXPOSE 3000
CMD ["node", "src/server.js"]
```

### 2. Environment Configuration
```bash
# Development Environment
NODE_ENV=development
PORT=3000
DB_HOST=localhost
REDIS_HOST=localhost

# Production Environment
NODE_ENV=production
PORT=3000
DB_HOST=postgres-cluster
REDIS_HOST=redis-cluster
```

### 3. Scaling Strategy
```yaml
# Kubernetes Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: digital-wallet-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: digital-wallet-api
  template:
    metadata:
      labels:
        app: digital-wallet-api
    spec:
      containers:
      - name: api
        image: digital-wallet:latest
        ports:
        - containerPort: 3000
        env:
        - name: NODE_ENV
          value: "production"
```

---

## Conclusion

This low-level design document provides a comprehensive technical blueprint for implementing a secure, scalable digital wallet system. The architecture emphasizes:

- **Security First**: Multi-layered security with encryption, validation, and audit trails
- **Scalability**: Horizontal scaling capability with stateless API design
- **Reliability**: ACID compliance, error handling, and graceful degradation
- **Performance**: Optimized database design, caching, and monitoring
- **Maintainability**: Clean architecture, comprehensive logging, and documentation

The system is designed to handle enterprise-scale transaction volumes while maintaining security and compliance requirements for financial applications.


