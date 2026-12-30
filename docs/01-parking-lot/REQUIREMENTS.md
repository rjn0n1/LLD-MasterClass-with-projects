# Parking Lot Management System — Requirements

**Project:** Parking Lot Management System  
**Project Number:** 01  
**Learning Level:** Beginner / Foundation  
**Technology:** C# / .NET 11  
**Application Type:** Console Application (initial implementation)

---

## 1. Project Objective

Design and implement a Parking Lot Management System using Object-Oriented Programming and Low-Level Design principles.

The system should manage parking floors, parking spots, vehicles, parking allocation, parking tickets, payments and parking charges.

The primary learning objectives are:

- Object-Oriented Programming (OOP)
- Domain Modelling
- SOLID Principles
- Design Patterns
- Object Relationships
- Basic Concurrency and Thread Safety

---

## 2. Scope

The initial system will support:

1. Multiple parking floors.
2. Multiple vehicle types.
3. Multiple parking spot types.
4. Automatic parking spot allocation.
5. Parking ticket generation.
6. Parking fee calculation.
7. Payment processing.
8. Parking spot release.
9. Parking availability information.
10. Prevention of double allocation.

The initial implementation will focus on core domain logic and business behaviour. APIs, databases, user interfaces and hardware integration are outside the initial scope.

---

## 3. Vehicle Types

The system should support the following vehicle types:

| Vehicle Type | Description |
|---|---|
| Motorcycle | Two-wheeler vehicle |
| Car | Passenger car |
| Truck | Heavy or large vehicle |

### Initial Vehicle Information

Every vehicle should have:

- Registration number.
- Vehicle type.

Vehicle-specific properties may be introduced when required by the domain.

---

## 4. Parking Spot Types

The system should support:

| Spot Type | Intended Vehicle |
|---|---|
| Motorcycle | Motorcycle |
| Compact | Car |
| Large | Motorcycle, Car or Truck |

### Vehicle and Parking Spot Compatibility

| Vehicle | Motorcycle Spot | Compact Spot | Large Spot |
|---|---|---|---|
| Motorcycle | Yes | No | Yes |
| Car | No | Yes | Yes |
| Truck | No | No | Yes |

The system must validate compatibility before allocating a parking spot.

---

## 5. Functional Requirements

### FR-01: Multiple Parking Floors

The system must support multiple parking floors within a parking lot.

Each floor should contain multiple parking spots.

### FR-02: Multiple Vehicle Types

The system must support Motorcycle, Car and Truck vehicle types.

### FR-03: Multiple Parking Spot Types

The system must support Motorcycle, Compact and Large parking spot types.

### FR-04: Parking Spot Allocation

The system must automatically allocate a suitable available parking spot to an incoming vehicle.

The allocated spot must be compatible with the vehicle type.

### FR-05: Parking Ticket Generation

The system must generate a unique parking ticket when a vehicle is successfully allocated a parking spot.

The ticket should contain the necessary parking session information.

### FR-06: Parking Fee Calculation

The system must calculate parking charges based on the parking duration.

The pricing logic should be designed so that different pricing strategies can be supported.

### FR-07: Payment Processing

The system must support payment for parking charges before completing vehicle exit.

### FR-08: Parking Spot Release

After successful exit and payment, the system must release the allocated parking spot so that it becomes available for another vehicle.

### FR-09: Parking Availability

The system must provide parking availability information.

Availability should be identifiable by parking floor and parking spot type.

### FR-10: Prevent Double Allocation

The system must prevent the same parking spot from being allocated to multiple vehicles simultaneously.

---

## 6. Initial Domain Entities and Components

The following are initial design candidates. Their final responsibilities and relationships will be established during domain modelling.

| Entity / Component | Initial Purpose |
|---|---|
| ParkingLot | Represents the overall parking facility |
| ParkingFloor | Represents an individual parking floor |
| ParkingSpot | Represents an individual parking space |
| Vehicle | Common abstract representation of a vehicle |
| Car | Represents a car |
| Motorcycle | Represents a motorcycle |
| Truck | Represents a truck |
| ParkingTicket | Represents a parking session |
| IPricingStrategy | Defines the parking fee calculation contract |

Additional services and supporting classes may be introduced when justified by actual requirements.

---

## 7. Initial Business Rules

1. A parking spot can accommodate only one vehicle at a time.
2. A vehicle must be allocated a compatible parking spot.
3. An occupied parking spot cannot be allocated again.
4. A parking ticket must be generated for a successful parking allocation.
5. Parking duration determines the parking charge.
6. A parking spot becomes available again after successful vehicle exit.
7. A vehicle can park only when a suitable available spot exists.

---

## 8. Non-Functional and Design Considerations

These are initial engineering considerations rather than detailed performance specifications.

### NFR-01: Maintainability

The system should have clearly separated responsibilities and maintainable domain classes.

### NFR-02: Extensibility

The design should allow additional vehicle types, parking spot types and pricing strategies without unnecessary changes to existing code.

### NFR-03: Correctness

Parking allocation and release operations must maintain correct parking spot occupancy.

### NFR-04: Thread Safety

The design should prevent concurrent operations from allocating the same parking spot to multiple vehicles.

Concurrency mechanisms will be introduced progressively during implementation.

---

## 9. Out of Scope for Initial Implementation

The following are intentionally excluded from the initial version:

- Web or mobile user interface.
- Hardware integration and parking sensors.
- Real payment gateway integration.
- Authentication and authorization.
- Cloud deployment.
- Distributed parking lot management.
- Production monitoring and analytics.

These may be explored separately if they provide meaningful learning value.

---

## 10. Initial Acceptance Criteria

The initial implementation should demonstrate that:

1. A parking lot can contain multiple floors.
2. Each floor can contain multiple parking spots.
3. Different vehicle and parking spot types are supported.
4. A suitable available spot can be allocated.
5. An occupied spot cannot be allocated again.
6. A parking ticket is generated for successful entry.
7. Parking charges can be calculated based on duration.
8. Payment can be processed.
9. Successful exit releases the parking spot.
10. Parking availability can be retrieved.

---

## 11. Learning and Implementation Status

| Area | Status |
|---|---|
| Initial requirements | Defined |
| Vehicle domain modelling | Under development |
| Inheritance and composition | Discussed |
| Abstract class vs interface | Discussed |
| Class responsibilities | In progress |
| Final domain model | Pending |
| C# implementation | Not started |
| Concurrency implementation | Pending |

---

## 12. Design Evolution

This document defines the initial business requirements.

As the project progresses:

- New requirements should be added only when justified.
- Existing requirements should be revised when a design decision or clarified business rule changes them.
- Design explanations and reasoning should be maintained separately in `DESIGN_NOTES.md`.
- Classroom questions and answers should be maintained in `CLASSROOM_QUESTION_TRACKER.md`.

**Important:** Requirements describe what the system must do. Design documents explain how and why we choose to implement it.