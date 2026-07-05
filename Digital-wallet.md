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

    User ||--o{ Wallet : owns
    User ||--|| SecuritySettings : has
    User ||--o{ UserSession : has
    User ||--o{ AuditLog : generates
    Wallet ||--o{ Transaction : source
    Wallet ||--o{ Transaction : destination
    Transaction ||--o{ AuditLog : generates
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
erDiagram
    USERS {
        uuid id PK
        varchar email UK
        varchar password_hash
        varchar first_name
        varchar last_name
        varchar phone
        date date_of_birth
        boolean is_verified
        boolean is_active
        varchar kyc_status
        timestamp created_at
        timestamp updated_at
        timestamp last_login
    }

    WALLETS {
        uuid id PK
        uuid id FK
        varchar currency
        decimal balance
        decimal frozen_balance
        boolean is_active
        varchar wallet_address UK
        timestamp created_at
        timestamp updated_at
    }

    TRANSACTIONS {
        uuid id PK
        uuid from_wallet_id FK
        uuid to_wallet_id FK
        decimal amount
        varchar currency
        decimal fee
        varchar status
        varchar transaction_type
        text description
        varchar reference_id UK
        varchar external_transaction_id
        timestamp created_at
        timestamp confirmed_at
        jsonb metadata
    }

    TRANSACTION_HISTORY {
        uuid id PK
        uuid transaction_id FK
        varchar status
        timestamp timestamp
        text notes
        uuid created_by FK
    }

    USER_SESSIONS {
        uuid id PK
        uuid user_id FK
        varchar session_token UK
        inet ip_address
        text user_agent
        boolean is_active
        timestamp expires_at
        timestamp created_at
    }

    SECURITY_SETTINGS {
        uuid id PK
        uuid user_id FK
        boolean two_factor_enabled
        varchar two_factor_secret
        decimal daily_transaction_limit
        decimal monthly_transaction_limit
        decimal require_verification_for_amount
        timestamp created_at
        timestamp updated_at
    }

    AUDIT_LOGS {
        uuid id PK
        uuid user_id FK
        varchar action
        varchar resource_type
        uuid resource_id
        jsonb old_values
        jsonb new_values
        inet ip_address
        text user_agent
        timestamp timestamp
    }

    USERS ||--o{ WALLETS : owns
    USERS ||--|| SECURITY_SETTINGS : has
    USERS ||--o{ USER_SESSIONS : has
    USERS ||--o{ AUDIT_LOGS : generates
    WALLETS ||--o{ TRANSACTIONS : source
    WALLETS ||--o{ TRANSACTIONS : destination
    TRANSACTIONS ||--o{ TRANSACTION_HISTORY : has
    USERS ||--o{ TRANSACTION_HISTORY : creates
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

- Transaction fraud detection
