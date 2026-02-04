# Movie Ticket Booking System - Low-Level Design Document

## Table of Contents
1. [System Overview](#system-overview)
2. [Architecture](#architecture)
3. [Core Components](#core-components)
4. [Data Models](#data-models)
5. [Concurrency Design](#concurrency-design)
6. [Database Design](#database-design)
7. [API Design](#api-design)
8. [Error Handling](#error-handling)
9. [Performance Considerations](#performance-considerations)
10. [Security Design](#security-design)
11. [Deployment Architecture](#deployment-architecture)

---

## System Overview

### Purpose
A high-performance, thread-safe movie ticket booking system designed to handle concurrent bookings, real-time seat management, and payment processing with enterprise-grade reliability.

### Key Requirements
- **High Concurrency**: Support 1000+ concurrent users
- **Real-time Updates**: Instant seat availability updates
- **Data Consistency**: ACID compliance for booking operations
- **Scalability**: Horizontal scaling capability
- **Fault Tolerance**: Graceful handling of failures
- **Performance**: <100ms response time for booking operations

---

## Architecture

### System Architecture Diagram
```
┌─────────────────────────────────────────────────────────────┐
│                    Load Balancer                            │
└─────────────────────┬───────────────────────────────────────┘
                      │
┌─────────────────────┴───────────────────────────────────────┐
│                  API Gateway                                 │
│  ┌─────────────────┐  ┌─────────────────┐                  │
│  │ Authentication  │  │   Rate Limiting │                  │
│  └─────────────────┘  └─────────────────┘                  │
└─────────────────────┬───────────────────────────────────────┘
                      │
┌─────────────────────┴───────────────────────────────────────┐
│                Application Layer                            │
│  ┌─────────────────┐  ┌─────────────────┐                  │
│  │ BookingController│  │  ShowController │                  │
│  └─────────────────┘  └─────────────────┘                  │
└─────────────────────┬───────────────────────────────────────┘
                      │
┌─────────────────────┴───────────────────────────────────────┐
│                     Services Layer                         │
│  ┌─────────────────┐  ┌─────────────────┐                  │
│  │ BookingService  │  │  ShowService    │                  │
│  │  (Thread-Safe)  │  │   (Cached)      │                  │
│  └─────────────────┘  └─────────────────┘                  │
└─────────────────────┬───────────────────────────────────────┘
                      │
┌─────────────────────┴───────────────────────────────────────┐
│                  Repository Layer                           │
│  ┌─────────────────┐  ┌─────────────────┐                  │
│  │BookingRepository│  │ ShowRepository  │                  │
│  │  (Transactions) │  │   (Optimized)   │                  │
│  └─────────────────┘  └─────────────────┘                  │
└─────────────────────┬───────────────────────────────────────┘
                      │
┌─────────────────────┴───────────────────────────────────────┐
│                  Database Layer                             │
│  ┌─────────────────┐  ┌─────────────────┐                  │
│  │   Primary DB    │  │   Read Replica  │                  │
│  │   (MySQL)       │  │   (MySQL)       │                  │
│  └─────────────────┘  └─────────────────┘                  │
└─────────────────────────────────────────────────────────────┘
```

### Component Interaction Flow
```
User Request → API Gateway → Controller → Service → Repository → Database
     ↑                                                            ↓
Response ← JSON/HTTP ← Controller ← Service ← Repository ← Database
```

---

## Core Components

### 1. Domain Models

#### Movie Entity
```cpp
class Movie {
    int id_;
    std::string title_;
    std::chrono::system_clock::time_point releaseDate_;
    MovieStatus status_;
    // ... other attributes
    
public:
    // Thread-safe getters/setters
    // Serialization methods
    // Business logic methods
};
```

**Key Features:**
- Immutable ID with thread-safe access
- Status management with validation
- JSON serialization for API responses

#### Show Entity
```cpp
class Show {
    std::atomic<ShowStatus> status_;
    std::vector<std::unique_ptr<ShowSeat>> showSeats_;
    mutable std::shared_mutex mutex_;
    
public:
    // Thread-safe seat operations
    bool lockSeats(const std::vector<int>& seatIds, int bookingId);
    std::vector<ShowSeat*> getAvailableSeats();
};
```

**Key Features:**
- Atomic status updates for thread safety
- Shared mutex for read-heavy operations
- Optimized seat lookup with O(1) access

#### Booking Entity
```cpp
class Booking {
    std::atomic<BookingStatus> bookingStatus_;
    std::atomic<PaymentStatus> paymentStatus_;
    std::chrono::system_clock::time_point expiresAt_;
    mutable std::mutex mutex_;
    
public:
    bool confirmBooking();
    bool cancelBooking();
    bool isExpired() const;
};
```

**Key Features:**
- Atomic status management
- Expiration handling
- Thread-safe state transitions

### 2. Service Layer

#### BookingService
```cpp
class BookingService {
    std::unordered_map<int, std::unique_ptr<std::mutex>> showMutexes_;
    std::thread cleanupThread_;
    std::atomic<bool> running_;
    
public:
    std::future<BookingResult> initiateBookingAsync(const SeatSelectionRequest& request);
    BookingResult confirmBooking(int bookingId, const std::string& paymentId);
    
private:
    std::mutex& getShowMutex(int showId);
    void cleanupWorker();
};
```

**Design Decisions:**
- **Per-show mutexes**: Prevents global locking bottleneck
- **Async operations**: Non-blocking booking initiation
- **Background cleanup**: Automatic expired booking removal
- **Thread pool**: Configurable worker threads

#### ShowService
```cpp
class ShowService {
    std::unordered_map<int, std::unique_ptr<Show>> showCache_;
    std::chrono::seconds cacheExpiry_;
    mutable std::shared_mutex cacheMutex_;
    
public:
    std::unique_ptr<Show> getShow(int showId);
    bool hasTimeConflict(const ShowCreationRequest& request);
};
```

**Design Decisions:**
- **LRU Cache**: Frequently accessed shows in memory
- **Shared mutex**: Concurrent read access
- **Cache expiry**: Automatic stale data removal

### 3. Repository Layer

#### Repository Pattern Implementation
```cpp
template<typename T>
class Repository {
    std::unique_ptr<DatabaseConnection> connection_;
    
public:
    std::future<std::unique_ptr<T>> findByIdAsync(int id);
    std::vector<std::unique_ptr<T>> saveBatch(const std::vector<T>& entities);
    Transaction beginTransaction();
};
```

**Features:**
- Generic repository with type safety
- Async database operations
- Transaction management
- Connection pooling

---

## Concurrency Design

### Thread Safety Strategy

#### 1. Fine-Grained Locking
```cpp
// Per-show locking to maximize concurrency
std::unordered_map<int, std::unique_ptr<std::mutex>> showMutexes_;

std::mutex& getShowMutex(int showId) {
    std::lock_guard<std::mutex> lock(showMutexesMutex_);
    if (!showMutexes_[showId]) {
        showMutexes_[showId] = std::make_unique<std::mutex>();
    }
    return *showMutexes_[showId];
}
```

#### 2. Atomic Operations
```cpp
class ShowSeat {
    std::atomic<ShowSeatStatus> status_;
    std::atomic<int> bookingId_;
    
public:
    bool lockSeat(int newBookingId) {
        ShowSeatStatus expected = ShowSeatStatus::AVAILABLE;
        return status_.compare_exchange_strong(expected, ShowSeatStatus::LOCKED);
    }
};
```

#### 3. Lock-Free Data Structures
```cpp
// Atomic counters for statistics
std::atomic<int> activeBookings_{0};
std::atomic<long> totalRevenue_{0};
```

### Concurrency Control Mechanisms

#### 1. Optimistic Locking
```cpp
class Booking {
    std::atomic<int> version_;
    
    bool updateStatus(BookingStatus newStatus) {
        int currentVersion = version_.load();
        // Update with version check
        return version_.compare_exchange_strong(currentVersion, currentVersion + 1);
    }
};
```

#### 2. Pessimistic Locking
```cpp
bool BookingService::lockSeats(int showId, const std::vector<int>& seatIds, int bookingId) {
    std::lock_guard<std::mutex> lock(getShowMutex(showId));
    // Critical section for seat operations
}
```

#### 3. Deadlock Prevention
```cpp
// Always lock resources in consistent order
bool lockMultipleShows(const std::vector<int>& showIds) {
    std::sort(showIds.begin(), showIds.end()); // Consistent ordering
    std::vector<std::unique_lock<std::mutex>> locks;
    
    for (int showId : showIds) {
        locks.emplace_back(getShowMutex(showId));
    }
    return true;
}
```

---

## Database Design

### Schema Design

#### Core Tables
```sql
-- Movies table
CREATE TABLE movies (
    id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(255) NOT NULL,
    duration_minutes INT NOT NULL,
    status ENUM('now_showing', 'coming_soon', 'ended'),
    INDEX idx_status (status)
);

-- Shows table
CREATE TABLE shows (
    id INT PRIMARY KEY AUTO_INCREMENT,
    movie_id INT NOT NULL,
    screen_id INT NOT NULL,
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP NOT NULL,
    base_price DECIMAL(10,2) NOT NULL,
    status ENUM('scheduled', 'cancelled', 'completed'),
    INDEX idx_movie_screen (movie_id, screen_id),
    INDEX idx_time_range (start_time, end_time)
);

-- Show seats table
CREATE TABLE show_seats (
    id INT PRIMARY KEY AUTO_INCREMENT,
    show_id INT NOT NULL,
    seat_id INT NOT NULL,
    status ENUM('available', 'locked', 'booked') DEFAULT 'available',
    locked_until TIMESTAMP NULL,
    booking_id INT NULL,
    UNIQUE KEY uk_show_seat (show_id, seat_id),
    INDEX idx_status_locked (status, locked_until)
);
```

#### Indexing Strategy
```sql
-- Composite indexes for common queries
CREATE INDEX idx_booking_user_status ON bookings(user_id, booking_status);
CREATE INDEX idx_show_seat_availability ON show_seats(show_id, status, locked_until);

-- Covering indexes for performance
CREATE INDEX idx_booking_details ON bookings(id, user_id, show_id, booking_status) 
    INCLUDE (total_amount, booking_time);
```

### Database Connection Management

#### Connection Pool
```cpp
class ConnectionPool {
    std::queue<std::unique_ptr<DatabaseConnection>> available_;
    std::mutex queueMutex_;
    std::condition_variable condition_;
    size_t maxSize_;
    
public:
    std::unique_ptr<DatabaseConnection> getConnection() {
        std::unique_lock<std::mutex> lock(queueMutex_);
        condition_.wait(lock, [this] { return !available_.empty(); });
        
        auto conn = std::move(available_.front());
        available_.pop();
        return conn;
    }
};
```

#### Transaction Management
```cpp
class Transaction {
    std::unique_ptr<DatabaseConnection> connection_;
    bool isActive_;
    
public:
    bool commit() {
        if (!isActive_) return false;
        bool success = connection_->executeQuery("COMMIT");
        isActive_ = false;
        return success;
    }
    
    ~Transaction() {
        if (isActive_) {
            connection_->executeQuery("ROLLBACK");
        }
    }
};
```

---

## API Design

### RESTful API Endpoints

#### Booking Endpoints
```
POST   /api/v1/bookings              # Initiate booking
GET    /api/v1/bookings/{id}          # Get booking details
PUT    /api/v1/bookings/{id}/confirm  # Confirm booking
DELETE /api/v1/bookings/{id}          # Cancel booking
GET    /api/v1/users/{id}/bookings    # User booking history
```

#### Show Endpoints
```
GET    /api/v1/shows                  # List shows
POST   /api/v1/shows                  # Create show
GET    /api/v1/shows/{id}             # Show details
GET    /api/v1/shows/{id}/seats       # Available seats
POST   /api/v1/shows/{id}/seats/lock  # Lock seats
```

### Request/Response Format

#### Booking Request
```json
{
    "showId": 123,
    "seatIds": [45, 46, 47],
    "userId": 789,
    "lockDurationMinutes": 15
}
```

#### Booking Response
```json
{
    "success": true,
    "bookingId": "BK-2024-001234",
    "expiresAt": "2024-02-04T10:15:00Z",
    "totalAmount": 45.00,
    "seats": [
        {"seatId": 45, "row": "A", "number": 5, "price": 15.00},
        {"seatId": 46, "row": "A", "number": 6, "price": 15.00},
        {"seatId": 47, "row": "A", "number": 7, "price": 15.00}
    ]
}
```

---

## Error Handling

### Exception Hierarchy
```cpp
MovieBookingException
├── ValidationException
├── AuthenticationException
├── ResourceNotFoundException
├── ConflictException
│   ├── SeatAlreadyBookedException
│   └── ShowTimeConflictException
├── BusinessRuleException
│   ├── BookingExpiredException
│   └── InsufficientSeatsException
├── PaymentException
├── DatabaseException
├── ConcurrencyException
└── RateLimitException
```

### Error Response Format
```json
{
    "error": {
        "code": "SEAT_ALREADY_BOOKED",
        "message": "Seat A5 is already booked for this show",
        "details": {
            "seatId": 45,
            "showId": 123,
            "timestamp": "2024-02-04T09:30:00Z"
        },
        "retryable": false
    },
    "requestId": "req-abc123",
    "timestamp": "2024-02-04T09:30:00Z"
}
```

---

## Performance Considerations

### Caching Strategy

#### Multi-Level Caching
```
L1: Application Cache (Show objects)
L2: Redis Cache (Seat availability)
L3: Database (Persistent storage)
```

#### Cache Implementation
```cpp
class CacheManager {
    std::unordered_map<std::string, CacheEntry> cache_;
    std::chrono::seconds ttl_;
    mutable std::shared_mutex mutex_;
    
public:
    template<typename T>
    std::optional<T> get(const std::string& key) {
        std::shared_lock<std::shared_mutex> lock(mutex_);
        auto it = cache_.find(key);
        if (it != cache_.end() && !it->second.isExpired()) {
            return std::any_cast<T>(it->second.value);
        }
        return std::nullopt;
    }
};
```

### Database Optimization

#### Query Optimization
```cpp
// Prepared statements for performance
class PreparedStatements {
    MYSQL_STMT* lockSeatStmt_;
    MYSQL_STMT* updateBookingStmt_;
    
public:
    bool lockSeat(int showSeatId, int bookingId) {
        MYSQL_BIND bind[2];
        // Bind parameters and execute
        return mysql_stmt_execute(lockSeatStmt_) == 0;
    }
};
```

#### Batch Operations
```cpp
bool BookingRepository::updateStatusBatch(const std::vector<int>& bookingIds, 
                                          BookingStatus status) {
    std::string query = "UPDATE bookings SET booking_status = ? WHERE id IN (";
    query += std::string(std::to_string(bookingIds.size()), '?');
    query += ")";
    
    // Execute batch update
    return connection_->executeQuery(query);
}
```

---

## Security Design

### Authentication & Authorization

#### JWT Token Structure
```cpp
struct JWTToken {
    std::string userId;
    std::vector<std::string> roles;
    std::chrono::system_clock::time_point expiresAt;
    std::string signature;
};
```

#### Authorization Middleware
```cpp
class AuthMiddleware {
public:
    bool authenticate(const HttpRequest& request) {
        std::string token = request.getHeader("Authorization");
        return validateJWT(token);
    }
    
    bool authorize(const HttpRequest& request, const std::string& requiredRole) {
        auto user = extractUserFromToken(request);
        return user.hasRole(requiredRole);
    }
};
```

### Data Protection

#### Password Hashing
```cpp
class PasswordManager {
public:
    static std::string hashPassword(const std::string& password) {
        // Use bcrypt or Argon2
        return bcrypt_hashpw(password.c_str(), bcrypt_gensalt());
    }
    
    static bool verifyPassword(const std::string& password, const std::string& hash) {
        return bcrypt_checkpw(password.c_str(), hash.c_str()) == 0;
    }
};
```

#### Input Validation
```cpp
class InputValidator {
public:
    bool validateBookingRequest(const SeatSelectionRequest& request) {
        return validateShowId(request.showId) &&
               validateSeatIds(request.seatIds) &&
               validateUserId(request.userId);
    }
};
```

---

## Deployment Architecture

### Containerization

#### Docker Configuration
```dockerfile
FROM gcc:11-alpine AS builder
WORKDIR /app
COPY . .
RUN cmake . && make

FROM alpine:latest
RUN apk add --no-cache libmysqlclient
COPY --from=builder /app/movie_booking_system /usr/local/bin/
EXPOSE 8080
CMD ["movie_booking_system"]
```

#### Kubernetes Deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: movie-booking-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: movie-booking-api
  template:
    metadata:
      labels:
        app: movie-booking-api
    spec:
      containers:
      - name: api
        image: movie-booking:latest
        ports:
        - containerPort: 8080
        env:
        - name: DB_HOST
          value: "mysql-service"
        - name: REDIS_HOST
          value: "redis-service"
```

### Monitoring & Observability

#### Metrics Collection
```cpp
class MetricsCollector {
    std::atomic<int> bookingRequests_{0};
    std::atomic<int> successfulBookings_{0};
    std::atomic<long> totalResponseTime_{0};
    
public:
    void recordBookingRequest() { bookingRequests_++; }
    void recordSuccessfulBooking() { successfulBookings_++; }
    void recordResponseTime(std::chrono::milliseconds time) {
        totalResponseTime_ += time.count();
    }
};
```

#### Health Checks
```cpp
class HealthChecker {
public:
    bool isHealthy() {
        return checkDatabase() && checkCache() && checkExternalServices();
    }
    
private:
    bool checkDatabase() {
        auto conn = connectionPool_->getConnection();
        return conn && conn->ping();
    }
};
```

---

## Performance Benchmarks

### Target Performance Metrics
- **Response Time**: <100ms for 95th percentile
- **Throughput**: 1000+ bookings/second
- **Concurrency**: 10,000+ concurrent users
- **Availability**: 99.9% uptime
- **Data Consistency**: ACID compliance

### Load Testing Strategy
```cpp
class LoadTester {
public:
    void runConcurrentBookings(int threadCount, int requestsPerThread) {
        std::vector<std::thread> threads;
        
        for (int i = 0; i < threadCount; ++i) {
            threads.emplace_back([this, requestsPerThread]() {
                for (int j = 0; j < requestsPerThread; ++j) {
                    auto start = std::chrono::high_resolution_clock::now();
                    performBooking();
                    auto end = std::chrono::high_resolution_clock::now();
                    recordLatency(end - start);
                }
            });
        }
        
        for (auto& thread : threads) {
            thread.join();
        }
    }
};
```

---

## Conclusion

This low-level design provides a comprehensive foundation for building a scalable, high-performance movie ticket booking system in C++. The design emphasizes:

1. **Thread Safety**: Fine-grained locking and atomic operations
2. **Performance**: Caching, connection pooling, and optimized queries
3. **Reliability**: Comprehensive error handling and transaction management
4. **Scalability**: Modular architecture and async operations
5. **Security**: Authentication, authorization, and data protection

The system is designed to handle enterprise-scale loads while maintaining data consistency and providing excellent user experience.

---

**Document Version**: 1.0  
**Last Updated**: February 4, 2026  
**Author**: System Architecture Team

# Movie Ticket Booking System - UML & Flow Diagrams

## Table of Contents
1. [UML Class Diagrams](#uml-class-diagrams)
2. [Sequence Diagrams](#sequence-diagrams)
3. [Activity Diagrams](#activity-diagrams)
4. [Component Diagrams](#component-diagrams)
5. [Deployment Diagram](#deployment-diagram)

---

## UML Class Diagrams

### 1. Core Domain Models

```mermaid
classDiagram
    class Movie {
        -int id_
        -string title_
        -string description_
        -int durationMinutes_
        -string genre_
        -string language_
        -string rating_
        -chrono::system_clock::time_point releaseDate_
        -MovieStatus status_
        -string posterUrl_
        -chrono::system_clock::time_point createdAt_
        -chrono::system_clock::time_point updatedAt_
        
        +int getId() const
        +string getTitle() const
        +string getDescription() const
        +int getDurationMinutes() const
        +string getGenre() const
        +string getLanguage() const
        +string getRating() const
        +chrono::system_clock::time_point getReleaseDate() const
        +MovieStatus getStatus() const
        +string getPosterUrl() const
        +void setTitle(const string& title)
        +void setStatus(MovieStatus status)
        +string toJson() const
        +bool isNowShowing() const
    }

    class Show {
        -int id_
        -int movieId_
        -int screenId_
        -chrono::system_clock::time_point startTime_
        -chrono::system_clock::time_point endTime_
        -double basePrice_
        -atomic~ShowStatus~ status_
        -vector~unique_ptr~ShowSeat~~ showSeats_
        -chrono::system_clock::time_point createdAt_
        -chrono::system_clock::time_point updatedAt_
        -shared_mutex mutex_
        
        +int getId() const
        +int getMovieId() const
        +int getScreenId() const
        +chrono::system_clock::time_point getStartTime() const
        +chrono::system_clock::time_point getEndTime() const
        +double getBasePrice() const
        +ShowStatus getStatus() const
        +vector~ShowSeat*~ getAvailableSeats() const
        +bool lockSeats(const vector~int~& seatIds, int bookingId)
        +bool bookSeats(const vector~int~& seatIds, int bookingId)
        +string toJson() const
    }

    class ShowSeat {
        -int id_
        -int showId_
        -int seatId_
        -atomic~ShowSeatStatus~ status_
        -chrono::system_clock::time_point lockedUntil_
        -int bookingId_
        -double price_
        -mutex mutex_
        
        +int getId() const
        +int getShowId() const
        +int getSeatId() const
        +ShowSeatStatus getStatus() const
        +bool isAvailable() const
        +bool lockSeat(int bookingId, int lockDurationMinutes)
        +bool bookSeat(int bookingId)
        +bool releaseLock()
        +string toJson() const
    }

    class Booking {
        -int id_
        -int userId_
        -int showId_
        -atomic~BookingStatus~ bookingStatus_
        -atomic~PaymentStatus~ paymentStatus_
        -double totalAmount_
        -chrono::system_clock::time_point bookingTime_
        -chrono::system_clock::time_point expiresAt_
        -vector~unique_ptr~BookingSeat~~ bookingSeats_
        -string paymentId_
        -chrono::system_clock::time_point createdAt_
        -chrono::system_clock::time_point updatedAt_
        -mutex mutex_
        
        +int getId() const
        +int getUserId() const
        +int getShowId() const
        +BookingStatus getBookingStatus() const
        +PaymentStatus getPaymentStatus() const
        +double getTotalAmount() const
        +bool isExpired() const
        +bool canBeConfirmed() const
        +bool confirmBooking()
        +bool cancelBooking()
        +string toJson() const
    }

    class BookingSeat {
        -int id_
        -int bookingId_
        -int showSeatId_
        -double price_
        
        +int getId() const
        +int getBookingId() const
        +int getShowSeatId() const
        +double getPrice() const
        +string toJson() const
    }

    class User {
        -int id_
        -string username_
        -string email_
        -string passwordHash_
        -string firstName_
        -string lastName_
        -string phone_
        -bool isActive_
        -chrono::system_clock::time_point createdAt_
        -chrono::system_clock::time_point updatedAt_
        
        +int getId() const
        +string getUsername() const
        +string getEmail() const
        +string getPasswordHash() const
        +string getFullName() const
        +bool verifyPassword(const string& password) const
        +string toJson() const
    }

    Movie "1" -- "0..*" Show : "has"
    Show "1" -- "0..*" ShowSeat : "contains"
    Booking "1" -- "0..*" BookingSeat : "contains"
    Booking "1" -- "1" User : "belongs to"
    Booking "1" -- "1" Show : "for"
    BookingSeat "1" -- "1" ShowSeat : "references"
```

### 2. Service Layer Classes

```mermaid
classDiagram
    class BookingService {
        -unique_ptr~BookingRepository~ bookingRepository_
        -unique_ptr~ShowRepository~ showRepository_
        -unordered_map~int, unique_ptr~mutex~~ showMutexes_
        -mutex showMutexesMutex_
        -atomic~bool~ running_
        -thread cleanupThread_
        -condition_variable cleanupCondition_
        -mutex cleanupMutex_
        -int defaultLockDurationMinutes_
        -int cleanupIntervalMinutes_
        -int maxBookingRetries_
        
        +BookingService(unique_ptr~BookingRepository~, unique_ptr~ShowRepository~)
        +future~BookingResult~ initiateBookingAsync(const SeatSelectionRequest&)
        +BookingResult initiateBooking(const SeatSelectionRequest&)
        +future~BookingResult~ confirmBookingAsync(int bookingId, const string& paymentId)
        +BookingResult confirmBooking(int bookingId, const string& paymentId)
        +future~bool~ cancelBookingAsync(int bookingId, int userId)
        +bool cancelBooking(int bookingId, int userId)
        +future~vector~ShowSeat*~~ getAvailableSeatsAsync(int showId)
        +vector~ShowSeat*~ getAvailableSeats(int showId)
        +void start()
        +void stop()
        -mutex& getShowMutex(int showId)
        -BookingResult processBookingRequest(const SeatSelectionRequest&)
        -void cleanupWorker()
    }

    class ShowService {
        -unique_ptr~ShowRepository~ showRepository_
        -unordered_map~int, unique_ptr~Show~~ showCache_
        -mutex cacheMutex_
        -seconds cacheExpiry_
        -unordered_map~int, time_point~ cacheTimestamps_
        -int maxCacheSize_
        -bool enableCaching_
        
        +ShowService(unique_ptr~ShowRepository~)
        +future~unique_ptr~Show~~ createShowAsync(const ShowCreationRequest&)
        +unique_ptr~Show~ createShow(const ShowCreationRequest&)
        +future~unique_ptr~Show~~ getShowAsync(int showId)
        +unique_ptr~Show~ getShow(int showId)
        +future~vector~unique_ptr~Show~~ searchShowsAsync(const ShowSearchCriteria&)
        +vector~unique_ptr~Show~~ searchShows(const ShowSearchCriteria&)
        +future~bool~ hasTimeConflictAsync(const ShowCreationRequest&)
        +bool hasTimeConflict(const ShowCreationRequest&)
        +void clearCache()
        -void updateCache(int showId, unique_ptr~Show~)
        -unique_ptr~Show~ getFromCache(int showId)
    }

    class PaymentService {
        -unordered_map~string, unique_ptr~IPaymentGateway~~ gateways_
        -string defaultGateway_
        -mutex gatewaysMutex_
        -int maxRetries_
        -seconds retryDelay_
        -bool enableLogging_
        
        +PaymentService(const string& defaultGateway)
        +void addGateway(const string& name, unique_ptr~IPaymentGateway~)
        +future~PaymentResponse~ processPaymentAsync(const PaymentRequest&, const string&)
        +PaymentResponse processPayment(const PaymentRequest&, const string&)
        +future~RefundResponse~ processRefundAsync(const RefundRequest&, const string&)
        +RefundResponse processRefund(const RefundRequest&, const string&)
        +void setMaxRetries(int retries)
        +vector~string~ getAvailableGateways() const
        -IPaymentGateway* getGateway(const string& name) const
    }

    BookingService --> BookingRepository : "uses"
    BookingService --> ShowRepository : "uses"
    ShowService --> ShowRepository : "uses"
    PaymentService --> IPaymentGateway : "manages"
```

### 3. Repository Layer Classes

```mermaid
classDiagram
    class IRepository~T~ {
        <<interface>>
        +virtual~unique_ptr~T~~ findById(int id) = 0
        +virtual~vector~unique_ptr~T~~ findAll() = 0
        +virtual~unique_ptr~T~~ save(const T& entity) = 0
        +virtual~bool update(const T& entity) = 0
        +virtual~bool deleteById(int id) = 0
        +virtual~vector~unique_ptr~T~~ findByCondition(const string& condition) = 0
        +virtual~bool existsById(int id) = 0
        +virtual~int count() = 0
    }

    class Repository~T~ {
        -unique_ptr~DatabaseConnection~ connection_
        -string tableName_
        -function~unique_ptr~T~(const vector~string~&)~ rowMapper_
        -function~string(const T&)~ entitySerializer_
        
        +Repository(unique_ptr~DatabaseConnection~, const string&, function, function)
        +unique_ptr~T~ findById(int id)
        +vector~unique_ptr~T~~ findAll()
        +unique_ptr~T~ save(const T& entity)
        +bool update(const T& entity)
        +bool deleteById(int id)
        +vector~unique_ptr~T~~ findByCondition(const string& condition)
        +bool existsById(int id)
        +int count()
        +vector~unique_ptr~T~~ saveBatch(const vector~T~&)
        +future~unique_ptr~T~~ findByIdAsync(int id)
        -string buildSelectQuery(const string& condition) const
        -string buildInsertQuery(const T& entity) const
    }

    class BookingRepository {
        +BookingRepository(unique_ptr~DatabaseConnection~)
        +vector~unique_ptr~Booking~~ findByUserId(int userId)
        +vector~unique_ptr~Booking~~ findByShowId(int showId)
        +vector~unique_ptr~Booking~~ findByStatus(BookingStatus status)
        +vector~unique_ptr~Booking~~ findExpiredBookings()
        +bool lockSeatsForBooking(int bookingId, const vector~int~&)
        +bool releaseSeatsForBooking(int bookingId)
        +bool confirmSeatsForBooking(int bookingId)
        +int countByUserId(int userId)
        +double totalRevenueByShowId(int showId)
    }

    class ShowRepository {
        +ShowRepository(unique_ptr~DatabaseConnection~)
        +vector~unique_ptr~Show~~ findByMovieId(int movieId)
        +vector~unique_ptr~Show~~ findByScreenId(int screenId)
        +vector~unique_ptr~Show~~ findUpcomingShows(int days)
        +vector~unique_ptr~ShowSeat~~ getShowSeats(int showId)
        +vector~unique_ptr~ShowSeat~~ getAvailableShowSeats(int showId)
        +bool lockShowSeats(int showId, const vector~int~&, int bookingId)
        +bool bookShowSeats(int showId, const vector~int~&, int bookingId)
        +bool hasTimeConflict(int screenId, const time_point&, const time_point&)
        +int getAvailableSeatCount(int showId)
    }

    class DatabaseConnection {
        -MYSQL* connection_
        -string host_
        -string username_
        -string password_
        -string database_
        -int port_
        -bool isConnected_
        -mutex mutex_
        
        +DatabaseConnection(const string&, const string&, const string&, const string&, int)
        +bool connect()
        +void disconnect()
        +bool isConnected() const
        +bool executeQuery(const string& query)
        +vector~vector~string~~ fetchResults(const string& query)
        +bool beginTransaction()
        +bool commit()
        +bool rollback()
        +string escapeString(const string& input)
    }

    IRepository~T~ <|-- Repository~T~
    Repository~T~ <|-- BookingRepository
    Repository~T~ <|-- ShowRepository
    BookingRepository --> DatabaseConnection : "uses"
    ShowRepository --> DatabaseConnection : "uses"
```

### 4. Payment Gateway Classes

```mermaid
classDiagram
    class IPaymentGateway {
        <<interface>>
        +virtual~future~PaymentResponse~~ processPaymentAsync(const PaymentRequest&) = 0
        +virtual~PaymentResponse processPayment(const PaymentRequest&) = 0
        +virtual~future~RefundResponse~~ processRefundAsync(const RefundRequest&) = 0
        +virtual~RefundResponse processRefund(const RefundRequest&) = 0
        +virtual~future~PaymentStatus~~ checkPaymentStatusAsync(const string&) = 0
        +virtual~PaymentStatus checkPaymentStatus(const string&) = 0
        +virtual~string getGatewayName() const = 0
        +virtual~vector~PaymentMethod~~ getSupportedMethods() const = 0
        +virtual~bool validatePaymentDetails(const PaymentRequest&) = 0
    }

    class MockPaymentGateway {
        -unordered_map~string, PaymentResponse~ transactions_
        -mutex transactionsMutex_
        -double successRate_
        -milliseconds processingDelay_
        
        +MockPaymentGateway(double successRate, milliseconds delay)
        +future~PaymentResponse~~ processPaymentAsync(const PaymentRequest&)
        +PaymentResponse processPayment(const PaymentRequest&)
        +future~RefundResponse~~ processRefundAsync(const RefundRequest&)
        +RefundResponse processRefund(const RefundRequest&)
        +string getGatewayName() const
        +vector~PaymentMethod~~ getSupportedMethods() const
        +void setSuccessRate(double rate)
        -string generateTransactionId()
        -bool shouldSucceed()
    }

    class StripePaymentGateway {
        -string apiKey_
        -string webhookSecret_
        -string baseUrl_
        
        +StripePaymentGateway(const string&, const string&, const string&)
        +future~PaymentResponse~~ processPaymentAsync(const PaymentRequest&)
        +PaymentResponse processPayment(const PaymentRequest&)
        +future~RefundResponse~~ processRefundAsync(const RefundRequest&)
        +RefundResponse processRefund(const RefundRequest&)
        +string getGatewayName() const
        +vector~PaymentMethod~~ getSupportedMethods() const
        -string createStripePaymentIntent(const PaymentRequest&)
        -string makeHttpRequest(const string&, const string&, const string&)
    }

    class PaymentGatewayFactory {
        -static~unordered_map~string, function~unique_ptr~IPaymentGateway~()~~ gateways_
        
        +static void registerGateway(const string&, function)
        +static~unique_ptr~IPaymentGateway~~ createGateway(const string&)
        +static~vector~string~ getAvailableGateways()
        +static~unique_ptr~IPaymentGateway~~ createMockGateway(double)
        +static~unique_ptr~IPaymentGateway~~ createStripeGateway(const string&)
    }

    IPaymentGateway <|-- MockPaymentGateway
    IPaymentGateway <|-- StripePaymentGateway
    PaymentGatewayFactory ..> IPaymentGateway : "creates"
```

---

## Sequence Diagrams

### 1. Booking Flow Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant APIController as BookingController
    participant BookingService
    participant ShowService
    participant BookingRepository
    participant ShowRepository
    participant PaymentService
    participant Database

    User->>APIController: POST /api/v1/bookings
    APIController->>BookingService: initiateBooking(request)
    
    BookingService->>ShowService: getShow(showId)
    ShowService->>ShowRepository: findById(showId)
    ShowRepository->>Database: SELECT * FROM shows WHERE id = ?
    Database-->>ShowRepository: Show data
    ShowRepository-->>ShowService: Show object
    ShowService-->>BookingService: Show object
    
    BookingService->>BookingService: validateSeatSelection()
    BookingService->>BookingService: calculateTotalPrice()
    
    BookingService->>BookingRepository: save(pendingBooking)
    BookingRepository->>Database: INSERT INTO bookings...
    Database-->>BookingRepository: Booking ID
    BookingRepository-->>BookingService: Booking object
    
    BookingService->>ShowRepository: lockShowSeats(showId, seatIds, bookingId)
    ShowRepository->>Database: UPDATE show_seats SET status = 'locked'...
    Database-->>ShowRepository: Success/Failure
    ShowRepository-->>BookingService: Lock result
    
    alt Seats locked successfully
        BookingService->>BookingRepository: update(booking)
        BookingRepository->>Database: UPDATE bookings SET expires_at = ?
        Database-->>BookingRepository: Success
        BookingRepository-->>BookingService: Updated booking
        BookingService-->>APIController: BookingResult(success=true)
    else Seat locking failed
        BookingService->>BookingRepository: deleteById(bookingId)
        BookingRepository->>Database: DELETE FROM bookings WHERE id = ?
        BookingRepository-->>BookingService: Deleted
        BookingService-->>APIController: BookingResult(success=false)
    end
    
    APIController-->>User: Booking response with bookingId
    
    Note over User,Database: Payment Flow
    User->>APIController: PUT /api/v1/bookings/{id}/confirm
    APIController->>PaymentService: processPayment(paymentRequest)
    PaymentService->>PaymentGateway: processPayment(request)
    PaymentGateway-->>PaymentService: PaymentResponse
    
    alt Payment successful
        PaymentService-->>APIController: PaymentResponse(success=true)
        APIController->>BookingService: confirmBooking(bookingId, paymentId)
        BookingService->>ShowRepository: bookShowSeats(showId, seatIds, bookingId)
        ShowRepository->>Database: UPDATE show_seats SET status = 'booked'...
        BookingService->>BookingRepository: update(booking)
        BookingRepository->>Database: UPDATE bookings SET status = 'confirmed'
        BookingService-->>APIController: Booking confirmed
    else Payment failed
        PaymentService-->>APIController: PaymentResponse(success=false)
        APIController->>BookingService: releaseExpiredBooking(bookingId)
        BookingService->>ShowRepository: releaseSeatsForBooking(bookingId)
        ShowRepository->>Database: UPDATE show_seats SET status = 'available'
    end
    
    APIController-->>User: Final booking status
```

### 2. Seat Locking Concurrency Sequence Diagram

```mermaid
sequenceDiagram
    participant User1
    participant User2
    participant BookingService1
    participant BookingService2
    participant ShowRepository
    participant Database

    User1->>BookingService1: Request seats [A1, A2]
    User2->>BookingService2: Request seats [A2, A3]
    
    BookingService1->>BookingService1: getShowMutex(showId)
    BookingService2->>BookingService2: getShowMutex(showId)
    
    Note over BookingService1,BookingService2: Both try to acquire same mutex
    
    BookingService1->>BookingService1: Acquire mutex (first)
    BookingService2->>BookingService2: Wait for mutex
    
    BookingService1->>ShowRepository: lockShowSeats(showId, [A1, A2], bookingId1)
    ShowRepository->>Database: BEGIN TRANSACTION
    ShowRepository->>Database: SELECT status FROM show_seats WHERE seat_id IN (A1, A2) FOR UPDATE
    Database-->>ShowRepository: A1=available, A2=available
    ShowRepository->>Database: UPDATE show_seats SET status='locked' WHERE seat_id IN (A1, A2)
    ShowRepository->>Database: COMMIT
    ShowRepository-->>BookingService1: Lock successful
    
    BookingService1->>BookingService1: Release mutex
    
    Note over BookingService1,BookingService2: User2 can now acquire mutex
    
    BookingService2->>BookingService2: Acquire mutex
    BookingService2->>ShowRepository: lockShowSeats(showId, [A2, A3], bookingId2)
    ShowRepository->>Database: BEGIN TRANSACTION
    ShowRepository->>Database: SELECT status FROM show_seats WHERE seat_id IN (A2, A3) FOR UPDATE
    Database-->>ShowRepository: A2=locked, A3=available
    ShowRepository->>Database: ROLLBACK (A2 already locked)
    ShowRepository-->>BookingService2: Lock failed (A2 not available)
    
    BookingService2->>BookingService2: Release mutex
    
    BookingService1-->>User1: Seats [A1, A2] locked successfully
    BookingService2-->>User2: Seat A2 not available
```

### 3. Payment Processing Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant BookingController
    participant PaymentService
    participant PaymentGatewayFactory
    participant StripeGateway
    participant BookingService
    participant Database

    User->>BookingController: Process payment for bookingId
    BookingController->>PaymentService: processPayment(paymentRequest)
    
    PaymentService->>PaymentGatewayFactory: createGateway("stripe")
    PaymentGatewayFactory-->>PaymentService: StripeGateway instance
    
    PaymentService->>StripeGateway: processPayment(request)
    
    StripeGateway->>StripeGateway: validatePaymentDetails()
    StripeGateway->>StripeGateway: createStripePaymentIntent()
    StripeGateway->>Stripe API: POST /v1/payment_intents
    Stripe API-->>StripeGateway: PaymentIntent response
    
    alt Payment successful
        StripeGateway-->>PaymentService: PaymentResponse(success=true, transactionId="txn_123")
        PaymentService->>BookingService: confirmBooking(bookingId, "txn_123")
        
        BookingService->>BookingService: updateBookingStatus(CONFIRMED)
        BookingService->>Database: UPDATE bookings SET status='confirmed', payment_id='txn_123'
        Database-->>BookingService: Success
        
        BookingService-->>PaymentService: Booking confirmed
        PaymentService-->>BookingController: Payment successful
        BookingController-->>User: Booking confirmed
        
    else Payment failed
        StripeGateway-->>PaymentService: PaymentResponse(success=false, error="Card declined")
        PaymentService->>BookingService: releaseExpiredBooking(bookingId)
        
        BookingService->>Database: UPDATE show_seats SET status='available' WHERE booking_id=?
        BookingService->>Database: UPDATE bookings SET status='expired' WHERE id=?
        Database-->>BookingService: Seats released
        
        BookingService-->>PaymentService: Booking expired
        PaymentService-->>BookingController: Payment failed
        BookingController-->>User: Payment failed, seats released
    end
```

---

## Activity Diagrams

### 1. Booking Process Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[User selects show and seats]
    B --> C{Validate seat selection}
    C -->|Invalid| D[Return error message]
    C -->|Valid| E[Create pending booking]
    E --> F[Lock seats in database]
    F --> G{Seats locked successfully?}
    G -->|No| H[Release booking]
    H --> I[Return seat unavailable error]
    G -->|Yes| J[Calculate total price]
    J --> K[Set booking expiry time]
    K --> L[Return booking confirmation]
    L --> M[User initiates payment]
    M --> N{Payment successful?}
    N -->|No| O[Release seat locks]
    O --> P[Mark booking as expired]
    P --> Q[Return payment failed]
    N -->|Yes| R[Confirm seat booking]
    R --> S[Update booking status]
    S --> T[Generate booking confirmation]
    T --> U[Send confirmation email]
    U --> V([End])
    
    D --> V
    I --> V
    Q --> V
```

### 2. Show Creation Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Admin enters show details]
    B --> C[Validate show data]
    C --> D{Data valid?}
    D -->|No| E[Return validation errors]
    D -->|Yes| F[Check time conflicts]
    F --> G{Time conflict exists?}
    G -->|Yes| H[Return conflict error]
    G -->|No| I[Create show record]
    I --> J[Generate show seats]
    J --> K[Save to database]
    K --> L{Database save successful?}
    L -->|No| M[Rollback transaction]
    M --> N[Return save error]
    L -->|Yes| O[Update cache]
    O --> P[Return show created]
    P --> Q([End])
    
    E --> Q
    H --> Q
    N --> Q
```

### 3. Seat Locking Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Receive seat lock request]
    B --> C[Acquire show mutex]
    C --> D[Check seat availability]
    D --> E{All seats available?}
    E -->|No| F[Release mutex]
    F --> G[Return unavailable seats]
    E -->|Yes| H[Begin database transaction]
    H --> I[Lock seats with SELECT FOR UPDATE]
    I --> J{Still available?}
    J -->|No| K[Rollback transaction]
    K --> L[Release mutex]
    L --> M[Return conflict error]
    J -->|Yes| N[Update seat status to locked]
    N --> O[Set lock expiry time]
    O --> P[Commit transaction]
    P --> Q{Commit successful?}
    Q -->|No| R[Rollback transaction]
    R --> L
    Q -->|Yes| S[Release mutex]
    S --> T[Return success response]
    T --> U([End])
    
    G --> U
    M --> U
```

---

## Component Diagrams

### 1. System Component Diagram

```mermaid
graph TD
    subgraph Presentation
        A[BookingController]
        B[ShowController]
        C[User Controller]
    end
    
    subgraph Service
        D[BookingService]
        E[ShowService]
        F[UserService]
        G[PaymentService]
    end
    
    subgraph Repository
        H[BookingRepository]
        I[ShowRepository]
        J[UserRepository]
    end
    
    subgraph Database
        K[MySQL Database]
        L[Redis Cache]
    end
    
    subgraph External
        M[Stripe Gateway]
        N[Email Service]
    end
    
    subgraph Infrastructure
        O[Logger]
        P[Metrics Collector]
        Q[Health Checker]
    end

    A --> D
    B --> E
    C --> F
    
    D --> H
    D --> I
    D --> G
    
    E --> I
    F --> J
    
    H --> K
    I --> K
    J --> K
    
    E --> L
    D --> L
    
    G --> M
    D --> N
    
    D --> O
    E --> O
    G --> P
    
    K --> Q
    L --> Q
```

### 2. Payment Component Diagram

```mermaid
graph TD
    A[Payment Controller] --> B[Payment Service]
    
    B --> C[Payment Gateway Factory]
    B --> D[Payment Repository]
    B --> E[Transaction Logger]
    
    C --> F[Mock Gateway]
    C --> G[Stripe Gateway]
    C --> H[PayPal Gateway]
    
    G --> I[Stripe API]
    H --> J[PayPal API]
    
    D --> K[MySQL Database]
    E --> L[Elasticsearch]
    
    B --> M[Retry Manager]
    B --> N[Fraud Detector]
```

---

## Deployment Diagram

```mermaid
graph TD
    subgraph LoadBalancer
        A[Nginx Load Balancer]
    end
    
    subgraph ApplicationServers
        B[Movie Booking API 1]
        C[Movie Booking API 2]
        D[Movie Booking API 3]
        E[Logger Instance 1]
        F[Logger Instance 2]
        G[Logger Instance 3]
    end
    
    subgraph DatabaseCluster
        H[MySQL Master]
        I[MySQL Slave 1]
        J[MySQL Slave 2]
    end
    
    subgraph CacheLayer
        K[Redis Cluster]
    end
    
    subgraph ExternalServices
        L[Stripe Payment Gateway]
        M[Email Service]
        N[SMS Service]
    end
    
    subgraph Monitoring
        O[Prometheus]
        P[Grafana]
        Q[ELK Stack]
    end
    
    A --> B
    A --> C
    A --> D
    
    B --> H
    C --> H
    D --> H
    
    B --> I
    C --> J
    D --> I
    
    B --> K
    C --> K
    D --> K
    
    B --> L
    C --> L
    D --> L
    
    B --> M
    C --> M
    D --> M
    
    E --> Q
    F --> Q
    G --> Q
    
    B --> O
    C --> O
    D --> O
    
    O --> P
```

---

## Class Relationships Summary

### Inheritance Hierarchy
```
IRepository<T> (Interface)
├── Repository<T> (Template Base)
│   ├── BookingRepository
│   └── ShowRepository
└── UserRepository

IPaymentGateway (Interface)
├── MockPaymentGateway
├── StripePaymentGateway
└── PayPalGateway

MovieBookingException (Base)
├── ValidationException
├── AuthenticationException
├── ResourceNotFoundException
├── ConflictException
├── BusinessRuleException
├── PaymentException
├── DatabaseException
├── ConcurrencyException
└── RateLimitException
```

### Composition Relationships
```
BookingService
├── BookingRepository
├── ShowRepository
├── showMutexes_ (unordered_map)
└── cleanupThread_ (std::thread)

Show
├── showSeats_ (vector<unique_ptr<ShowSeat>>)
└── mutex_ (shared_mutex)

Booking
├── bookingSeats_ (vector<unique_ptr<BookingSeat>>)
└── mutex_ (std::mutex)
```

### Association Relationships
```
User 1--* Booking (one-to-many)
Movie 1--* Show (one-to-many)
Show 1--* ShowSeat (one-to-many)
Booking 1--* BookingSeat (one-to-many)
ShowSeat 1--1 BookingSeat (one-to-one)
```

These diagrams provide a comprehensive visual representation of the C++ movie ticket booking system's architecture, design patterns, and interactions between components.
