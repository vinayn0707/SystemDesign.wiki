Parking Lot:
[ParkingLot_Design.md](https://github.com/user-attachments/files/24859131/ParkingLot_Design.md)

# Parking Lot System - Design Document

## Table of Contents
1. [High-Level Design](#high-level-design)
   - [System Architecture](#system-architecture)
   - [Core Components](#core-components)
   - [APIs](#apis)
   - [Data Flow](#data-flow)

2. [Low-Level Design](#low-level-design)
   - [Class Diagrams](#class-diagrams)
   - [Database Schema](#database-schema)
   - [Algorithms](#algorithms)
   - [Error Handling](#error-handling)

3. [Scalability & Performance](#scalability--performance)
4. [Future Enhancements](#future-enhancements)

## High-Level Design

### System Architecture
```
+-------------------+     +------------------+     +------------------+
|    Client App     |     |   Parking Lot    |     |   Payment       |
|  (Entry/Exit)     |<--->|   Management     |<--->|   Gateway       |
+-------------------+     |   System         |     +------------------+
                          +------------------+     |                  |
                                  ^                |   Notification   |
                                  |                |   Service        |
                                  v                +------------------+
                          +------------------+
                          |   Database       |
                          |   (Persistent    |
                          |    Storage)      |
                          +------------------+
```

### Core Components

1. **Entry/Exit System**
   - Handles vehicle entry and exit
   - Generates tickets and processes payments
   - Manages barriers/gates

2. **Parking Management**
   - Slot allocation and deallocation
   - Real-time availability tracking
   - Rate calculation

3. **Payment Processing**
   - Handles payment transactions
   - Supports multiple payment methods
   - Generates receipts

4. **Notification Service**
   - Sends alerts and notifications
   - Handles email/SMS confirmations

### APIs

1. **Parking APIs**
   - `POST /api/park` - Park a vehicle
   - `POST /api/exit` - Process vehicle exit
   - `GET /api/availability` - Check slot availability

2. **Payment APIs**
   - `POST /api/payment/process` - Process payment
   - `GET /api/payment/receipt/{ticketId}` - Get payment receipt

3. **Admin APIs**
   - `GET /api/admin/occupancy` - Get current occupancy stats
   - `POST /api/admin/rates` - Update parking rates

### Data Flow

1. **Entry Flow**
   - Vehicle arrives at entry
   - System checks for available slot
   - If available, generates ticket and opens gate
   - Updates slot status to occupied

2. **Exit Flow**
   - Vehicle arrives at exit
   - System calculates parking fee
   - Processes payment
   - Updates slot status to available
   - Opens exit gate

## Low-Level Design

### Class Diagrams

#### Core Class Diagram

```mermaid
classDiagram
    class Vehicle {
        -string licenseNumber
        -VehicleType type
        -string ownerName
        -string ownerContact
        +getLicenseNumber()
        +getType()
        +getOwnerName()
        +getOwnerContact()
        +validateLicenseNumber()
    }
    
    class ParkingSlot {
        -int slotNumber
        -bool isOccupied
        -Vehicle* vehicle
        -VehicleType slotType
        -string floorNumber
        -bool isReserved
        +isAvailable()
        +canPark(VehicleType)
        +parkVehicle(Vehicle*)
        +vacateSlot()
        +getSlotInfo()
        +reserveSlot()
        +releaseReservation()
    }
    
    class ParkingTicket {
        -string ticketNumber
        -time_t entryTime
        -time_t exitTime
        -double amountCharged
        -bool isPaid
        -Vehicle* vehicle
        -ParkingSlot* slot
        -string paymentStatus
        +calculateFee()
        +processPayment()
        +getDuration()
        +markAsPaid()
        +generateReceipt()
    }
    
    class Payment {
        -string paymentId
        -double amount
        -time_t paymentTime
        -ParkingTicket* ticket
        -PaymentMethod method
        -PaymentStatus status
        +processPayment()
        +getReceipt()
        +refund()
        +validateAmount()
    }
    
    class ParkingLot {
        -vector~ParkingSlot*~ parkingSlots
        -map~string, ParkingTicket*~ activeTickets
        -double hourlyRate
        -string name
        -string address
        -int totalCapacity
        -int currentOccupancy
        +parkVehicle(Vehicle*)
        +exitParking(string)
        +getAvailableSpaces()
        +getOccupancyRate()
        +findAvailableSlot(VehicleType)
        +updateRates(double)
    }
    
    class EntryGate {
        -int gateId
        -bool isOpen
        -string location
        +openGate()
        +closeGate()
        +scanVehicle(Vehicle)
        +generateTicket()
        +displayMessage(string)
    }
    
    class ExitGate {
        -int gateId
        -bool isOpen
        -string location
        +openGate()
        +closeGate()
        +scanTicket(string)
        +processExit()
        +displayMessage(string)
    }
    
    class PaymentProcessor {
        -PaymentGateway gateway
        +processPayment(Payment)
        +validatePayment(Payment)
        +handleRefund(Payment)
        +getPaymentMethods()
    }
    
    class NotificationService {
        -vector~string~ emailAddresses
        -vector~string~ phoneNumbers
        +sendEmail(string, string)
        +sendSMS(string, string)
        +sendPushNotification(string, string)
        +subscribeToNotifications(string)
    }
    
    Vehicle "1" -- "1" ParkingTicket
    ParkingSlot "1" -- "1" ParkingTicket
    ParkingTicket "1" -- "1" Payment
    ParkingLot "1" -- "*" ParkingSlot
    ParkingLot "1" -- "*" ParkingTicket
    ParkingLot "1" -- "*" EntryGate
    ParkingLot "1" -- "*" ExitGate
    PaymentProcessor "1" -- "*" Payment
    NotificationService "1" -- "*" ParkingTicket
    EntryGate "1" -- "1" ParkingTicket
    ExitGate "1" -- "1" ParkingTicket
```

#### Design Patterns Implementation

```mermaid
classDiagram
    class ParkingSlotFactory {
        +createCarSlot(int) : ParkingSlot*
        +createMotorcycleSlot(int) : ParkingSlot*
        +createTruckSlot(int) : ParkingSlot*
        +createElectricSlot(int) : ParkingSlot*
    }
    
    class ParkingSlot {
        <<interface>>
        +isAvailable() : bool
        +parkVehicle(Vehicle*) : bool
        +vacateSlot() : void
    }
    
    class CarSlot {
        -int slotNumber
        -bool isOccupied
        +isAvailable() : bool
        +parkVehicle(Vehicle*) : bool
        +vacateSlot() : void
    }
    
    class MotorcycleSlot {
        -int slotNumber
        -bool isOccupied
        +isAvailable() : bool
        +parkVehicle(Vehicle*) : bool
        +vacateSlot() : void
    }
    
    class TruckSlot {
        -int slotNumber
        -bool isOccupied
        +isAvailable() : bool
        +parkVehicle(Vehicle*) : bool
        +vacateSlot() : void
    }
    
    class ElectricSlot {
        -int slotNumber
        -bool isOccupied
        -bool hasCharger
        +isAvailable() : bool
        +parkVehicle(Vehicle*) : bool
        +vacateSlot() : void
        +startCharging() : void
        +stopCharging() : void
    }
    
    class ParkingLotManager {
        -ParkingLotStrategy* strategy
        -vector~ParkingSlot*~ slots
        +setStrategy(ParkingLotStrategy*)
        +parkVehicle(Vehicle*) : bool
        +findAvailableSlot(VehicleType) : ParkingSlot*
    }
    
    class ParkingLotStrategy {
        <<interface>>
        +findAvailableSlot(vector~ParkingSlot*~, VehicleType) : ParkingSlot*
    }
    
    class NearestSlotStrategy {
        +findAvailableSlot(vector~ParkingSlot*~, VehicleType) : ParkingSlot*
    }
    
    class FirstAvailableStrategy {
        +findAvailableSlot(vector~ParkingSlot*~, VehicleType) : ParkingSlot*
    }
    
    class CompactSlotStrategy {
        +findAvailableSlot(vector~ParkingSlot*~, VehicleType) : ParkingSlot*
    }
    
    ParkingSlotFactory ..> ParkingSlot : creates
    ParkingSlot <|.. CarSlot
    ParkingSlot <|.. MotorcycleSlot
    ParkingSlot <|.. TruckSlot
    ParkingSlot <|.. ElectricSlot
    ParkingLotManager --> ParkingLotStrategy : uses
    ParkingLotStrategy <|.. NearestSlotStrategy
    ParkingLotStrategy <|.. FirstAvailableStrategy
    ParkingLotStrategy <|.. CompactSlotStrategy
```

### Sequence Diagrams

#### Vehicle Entry Flow

```mermaid
sequenceDiagram
    participant Driver
    participant EntryGate
    participant ParkingLot
    participant ParkingSlot
    participant ParkingTicket
    participant Database
    participant NotificationService

    Driver->>EntryGate: Arrives at entrance
    EntryGate->>EntryGate: Scan vehicle/license plate
    EntryGate->>ParkingLot: checkAvailability(vehicleType)
    ParkingLot->>ParkingSlot: findAvailableSlot(vehicleType)
    ParkingSlot-->>ParkingLot: returnAvailableSlot()
    
    alt Slot Available
        ParkingLot-->>EntryGate: slotAvailable(slot)
        EntryGate->>ParkingTicket: createTicket(vehicle, slot)
        ParkingTicket->>Database: saveTicket(ticket)
        Database-->>ParkingTicket: confirmSave()
        ParkingTicket-->>EntryGate: ticketCreated(ticketNumber)
        EntryGate->>ParkingSlot: occupySlot(vehicle)
        ParkingSlot->>Database: updateSlotStatus()
        EntryGate->>EntryGate: openGate()
        EntryGate->>Driver: Display ticket & slot info
        Driver->>EntryGate: Drive to assigned slot
        EntryGate->>EntryGate: closeGate()
        EntryGate->>NotificationService: sendEntryConfirmation(vehicle)
    else No Slot Available
        ParkingLot-->>EntryGate: noSlotAvailable()
        EntryGate->>Driver: Display "Parking Full"
    end
```

#### Vehicle Exit Flow

```mermaid
sequenceDiagram
    participant Driver
    participant ExitGate
    participant ParkingTicket
    participant PaymentProcessor
    participant PaymentGateway
    participant ParkingSlot
    participant Database
    participant NotificationService

    Driver->>ExitGate: Arrives at exit
    ExitGate->>Driver: Request ticket number
    Driver->>ExitGate: Provide ticket number
    ExitGate->>ParkingTicket: getTicket(ticketNumber)
    ParkingTicket->>Database: fetchTicketDetails()
    Database-->>ParkingTicket: returnTicketInfo()
    ParkingTicket->>ParkingTicket: calculateFee()
    ParkingTicket-->>ExitGate: returnFee(amount)
    
    ExitGate->>Driver: Display payment amount
    Driver->>ExitGate: Select payment method
    ExitGate->>PaymentProcessor: processPayment(amount, method)
    PaymentProcessor->>PaymentGateway: authorizePayment()
    PaymentGateway-->>PaymentProcessor: paymentStatus()
    
    alt Payment Successful
        PaymentProcessor-->>ExitGate: paymentSuccess()
        ExitGate->>ParkingTicket: markAsPaid()
        ParkingTicket->>Database: updatePaymentStatus()
        ParkingTicket->>ParkingSlot: vacateSlot()
        ParkingSlot->>Database: updateSlotStatus()
        ExitGate->>ExitGate: openGate()
        ExitGate->>Driver: Display "Thank you"
        Driver->>ExitGate: Exit parking lot
        ExitGate->>ExitGate: closeGate()
        ExitGate->>NotificationService: sendExitConfirmation(vehicle)
    else Payment Failed
        PaymentProcessor-->>ExitGate: paymentFailed()
        ExitGate->>Driver: Display "Payment Failed"
        ExitGate->>Driver: Request retry payment
    end
```

#### Payment Processing Sequence

```mermaid
sequenceDiagram
    participant ExitGate
    participant PaymentProcessor
    participant PaymentGateway
    participant BankAPI
    participant Database
    participant NotificationService

    ExitGate->>PaymentProcessor: initiatePayment(amount, method, ticket)
    
    alt Credit/Debit Card
        PaymentProcessor->>PaymentGateway: processCardPayment(cardDetails, amount)
        PaymentGateway->>BankAPI: validateCard()
        BankAPI-->>PaymentGateway: cardValidation()
        PaymentGateway->>BankAPI: chargeCard(amount)
        BankAPI-->>PaymentGateway: transactionResult()
        PaymentGateway-->>PaymentProcessor: paymentStatus()
    else UPI/Wallet
        PaymentProcessor->>PaymentGateway: processDigitalPayment(upiId, amount)
        PaymentGateway->>BankAPI: validateUPI()
        BankAPI-->>PaymentGateway: upiValidation()
        PaymentGateway->>BankAPI: transferFunds(amount)
        BankAPI-->>PaymentGateway: transferResult()
        PaymentGateway-->>PaymentProcessor: paymentStatus()
    else Cash
        PaymentProcessor->>PaymentProcessor: recordCashPayment(amount)
        PaymentProcessor-->>ExitGate: cashPaymentRecorded()
    end
    
    PaymentProcessor->>Database: savePaymentTransaction()
    PaymentProcessor->>NotificationService: sendPaymentReceipt()
    PaymentProcessor-->>ExitGate: finalPaymentStatus()
```

### Component Diagram

```mermaid
componentDiagram
    namespace "Frontend Layer" {
        [Mobile App] as MobileApp
        [Web Dashboard] as WebDashboard
        [Kiosk Terminal] as Kiosk
    }
    
    namespace "API Gateway" {
        [API Gateway] as Gateway
    }
    
    namespace "Microservices" {
        [Entry/Exit Service] as EntryExitService
        [Parking Management Service] as ParkingService
        [Payment Service] as PaymentService
        [Notification Service] as NotificationService
        [Analytics Service] as AnalyticsService
        [Admin Service] as AdminService
    }
    
    namespace "Data Layer" {
        [PostgreSQL DB] as Database
        [Redis Cache] as Cache
        [File Storage] as FileStorage
    }
    
    namespace "External Services" {
        [Payment Gateway] as PaymentGateway
        [SMS Gateway] as SMSGateway
        [Email Service] as EmailService
        [Map Service] as MapService
    }
    
    namespace "Infrastructure" {
        [Load Balancer] as LoadBalancer
        [Message Queue] as MessageQueue
        [Monitoring] as Monitoring
    }
    
    MobileApp --> Gateway
    WebDashboard --> Gateway
    Kiosk --> Gateway
    
    Gateway --> LoadBalancer
    LoadBalancer --> EntryExitService
    LoadBalancer --> ParkingService
    LoadBalancer --> PaymentService
    LoadBalancer --> NotificationService
    LoadBalancer --> AnalyticsService
    LoadBalancer --> AdminService
    
    EntryExitService --> Database
    EntryExitService --> Cache
    EntryExitService --> MessageQueue
    
    ParkingService --> Database
    ParkingService --> Cache
    ParkingService --> MessageQueue
    
    PaymentService --> Database
    PaymentService --> PaymentGateway
    PaymentService --> MessageQueue
    
    NotificationService --> SMSGateway
    NotificationService --> EmailService
    NotificationService --> MessageQueue
    
    AnalyticsService --> Database
    AnalyticsService --> FileStorage
    
    AdminService --> Database
    AdminService --> Cache
    
    MessageQueue --> NotificationService
    Monitoring --> EntryExitService
    Monitoring --> ParkingService
    Monitoring --> PaymentService
```

### State Diagrams

#### Parking Slot Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> Reserved : reserveSlot()
    Reserved --> Occupied : parkVehicle()
    Reserved --> Available : reservationTimeout()
    Occupied --> Available : vacateSlot()
    Occupied --> Maintenance : maintenanceRequired()
    Maintenance --> Available : maintenanceComplete()
    Available --> OutOfService : systemError()
    OutOfService --> Available : errorResolved()
    
    Available --> Available : checkAvailability()
    Occupied --> Occupied : updateVehicleInfo()
    Reserved --> Reserved : extendReservation()
```

#### Payment Transaction State

```mermaid
stateDiagram-v2
    [*] --> Initiated
    Initiated --> Processing : validatePayment()
    Processing --> Completed : paymentSuccess()
    Processing --> Failed : paymentFailure()
    Processing --> Cancelled : userCancel()
    Failed --> Initiated : retryPayment()
    Completed --> Refunded : initiateRefund()
    Refunded --> [*]
    Cancelled --> [*]
    Completed --> [*]
    
    Initiated --> Failed : validationError()
    Processing --> Failed : timeoutError()
    Refunded --> Failed : refundError()
```

### Activity Diagrams

#### Vehicle Entry Activity

```mermaid
activityDiagram
    start
    :Vehicle arrives at entrance;
    :Scan vehicle/license plate;
    :Validate vehicle information;
    
    if (Vehicle valid?) then (yes)
        :Check parking availability;
        if (Slot available?) then (yes)
            :Find suitable slot;
            :Generate parking ticket;
            :Save ticket to database;
            :Update slot status;
            :Open entry gate;
            :Display ticket info to driver;
            :Vehicle enters parking;
            :Close entry gate;
            :Send entry confirmation;
        else (no)
            :Display "Parking Full" message;
            :Suggest alternative parking;
        end
    else (no)
        :Display error message;
        :Alert security if needed;
    end
    stop
```

#### Payment Processing Activity

```mermaid
activityDiagram
    start
    :Vehicle arrives at exit;
    :Scan/enter ticket number;
    :Retrieve ticket from database;
    :Calculate parking fee;
    
    if (Payment required?) then (yes)
        :Display fee to driver;
        :Select payment method;
        
        if (Payment method = Card) then (yes)
            :Process card payment;
            :Validate with bank;
        else (no)
            if (Payment method = UPI) then (yes)
                :Process UPI payment;
                :Validate with UPI server;
            else (no)
                if (Payment method = Cash) then (yes)
                    :Record cash payment;
                else (no)
                    :Handle wallet payment;
                end
            end
        end
        
        if (Payment successful?) then (yes)
            :Update payment status;
            :Generate receipt;
            :Update slot status to available;
            :Open exit gate;
            :Send receipt via email/SMS;
        else (no)
            :Display payment failed;
            :Offer retry options;
        end
    else (no)
        :Display "Already Paid";
        :Open exit gate;
    end
    
    :Vehicle exits parking;
    :Close exit gate;
    stop
```

### Database Schema

```sql
-- Vehicles Table
CREATE TABLE vehicles (
    id INT PRIMARY KEY AUTO_INCREMENT,
    license_number VARCHAR(20) UNIQUE NOT NULL,
    type ENUM('CAR', 'TRUCK', 'MOTORCYCLE', 'ELECTRIC') NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Parking Slots Table
CREATE TABLE parking_slots (
    id INT PRIMARY KEY AUTO_INCREMENT,
    slot_number INT NOT NULL,
    type ENUM('CAR', 'TRUCK', 'MOTORCYCLE', 'ELECTRIC') NOT NULL,
    is_occupied BOOLEAN DEFAULT FALSE,
    vehicle_id INT NULL,
    FOREIGN KEY (vehicle_id) REFERENCES vehicles(id),
    UNIQUE(slot_number)
);

-- Parking Tickets Table
CREATE TABLE parking_tickets (
    id INT PRIMARY KEY AUTO_INCREMENT,
    ticket_number VARCHAR(20) UNIQUE NOT NULL,
    vehicle_id INT NOT NULL,
    slot_id INT NOT NULL,
    entry_time DATETIME NOT NULL,
    exit_time DATETIME,
    amount_charged DECIMAL(10,2),
    is_paid BOOLEAN DEFAULT FALSE,
    FOREIGN KEY (vehicle_id) REFERENCES vehicles(id),
    FOREIGN KEY (slot_id) REFERENCES parking_slots(id)
);

-- Payments Table
CREATE TABLE payments (
    id INT PRIMARY KEY AUTO_INCREMENT,
    payment_id VARCHAR(50) UNIQUE NOT NULL,
    ticket_id INT NOT NULL,
    amount DECIMAL(10,2) NOT NULL,
    payment_time DATETIME NOT NULL,
    payment_method ENUM('CASH', 'CREDIT_CARD', 'DEBIT_CARD', 'UPI', 'WALLET') NOT NULL,
    status ENUM('PENDING', 'COMPLETED', 'FAILED') DEFAULT 'PENDING',
    FOREIGN KEY (ticket_id) REFERENCES parking_tickets(id)
);
```

### Algorithms

1. **Slot Allocation**
   ```pseudo
   function findAvailableSlot(vehicleType):
       for each slot in parkingSlots:
           if slot.isAvailable() and slot.canPark(vehicleType):
               return slot
       return null
   ```

2. **Fee Calculation**
   ```pseudo
   function calculateFee(entryTime, exitTime, hourlyRate):
       duration = exitTime - entryTime
       hours = ceil(duration.hours())
       return hours * hourlyRate
   ```

3. **Payment Processing**
   ```pseudo
   function processPayment(ticket, paymentMethod, amount):
       if amount >= ticket.calculateFee():
           payment = createPayment(ticket, amount, paymentMethod)
           if payment.process():
               ticket.markAsPaid()
               return true
       return false
   ```

### Error Handling

1. **Slot Unavailable**
   - When no slots are available for the vehicle type
   - Return appropriate error message to the user

2. **Invalid Ticket**
   - When an invalid ticket is presented at exit
   - Log the attempt and alert security

3. **Payment Failure**
   - When payment processing fails
   - Retry logic and fallback payment methods

4. **System Errors**
   - Database connection issues
   - Hardware failures (gate not working, etc.)
   - Log all errors with appropriate severity levels

## Scalability & Performance

1. **Horizontal Scaling**
   - Microservices architecture for independent scaling
   - Load balancing for API requests

2. **Caching**
   - Cache frequently accessed data (e.g., slot availability)
   - Use Redis for in-memory caching

3. **Database Optimization**
   - Proper indexing on frequently queried columns
   - Database sharding for large deployments
   - Read replicas for reporting

4. **Performance Metrics**
   - Monitor API response times
   - Track database query performance
   - Set up alerts for performance degradation

## Future Enhancements

1. **Smart Parking**
   - Integration with sensors for real-time slot monitoring
   - Mobile app for remote booking

2. **Dynamic Pricing**
   - Surge pricing during peak hours
   - Special rates for regular customers

3. **Advanced Analytics**
   - Predictive analytics for peak hours
   - Revenue forecasting

4. **Integration**
   - Integration with navigation apps
   - Corporate parking management

5. **Access Control**
   - License plate recognition
   - RFID/NFC based access

6. **Electric Vehicle Support**
   - Charging station integration
   - Priority parking for EVs

7. **Multi-level Parking**
   - Support for multiple floors
   - Smart routing to nearest available slot

8. **Accessibility**
   - Priority parking for disabled
   - Voice assistance integration

