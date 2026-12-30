# LLD Masterclass — Classroom Question Tracker

**Project:** Parking Lot Management System  
**Language:** C#  
**Level:** Beginner / Foundation  
**Purpose:** Track design reasoning, conceptual understanding, mistakes, corrections and learning progress.

---

## Progress Summary

| Metric | Count |
|---|---:|
| Questions asked | 5 |
| Questions answered | 4 |
| Questions reviewed | 4 |
| Pending questions | 1 |

---

# Q01 — Vehicle Domain Modelling

**Topic:** Inheritance vs Enum vs Composition

**Status:** Answered and reviewed

### Question

Imagine our parking lot supports three vehicle types:

- Motorcycle
- Car
- Truck

How would you model these in C#?

Which design would you initially choose?

**Option A:** Abstract `Vehicle` class, inherited by `Car`, `Motorcycle` and `Truck`.

**Option B:** One `Vehicle` class with a `VehicleType` enum.

**Option C:** Use composition instead of inheritance.

**Option D:** A different approach.

Why would you choose your approach?

### My Answer

I would choose an abstract `Vehicle` class, then all other vehicle types would extend it.

My reasoning:

**Option A — Abstract Vehicle**

An abstract Vehicle class gives us the option to define concrete methods with default implementations and abstract methods that enforce a contract on method definition, such as method name, return type and arguments.

**Option B — One Vehicle class with enum**

In this case, we need to pass the VehicleType value for most operations.

Every vehicle would not have its own properties and operations.

**Option C — Composition**

A motorcycle is a vehicle rather than a vehicle containing a motorcycle.

A parking lot can have vehicles, where composition might apply.

### Evaluation

The initial inheritance decision is appropriate.

An abstract class is useful because different vehicle types share common identity, properties and potentially behaviour.

However, an enum is not inherently bad. It can be suitable when different types do not need significantly different behaviour or properties.

### Concepts Learned

- Inheritance represents an IS-A relationship.
- Composition represents a HAS-A relationship.
- Abstract classes can contain concrete and abstract methods.
- Enums represent classifications and finite sets of values.
- Choose inheritance based on meaningful shared characteristics and behaviour, not merely because two objects have an IS-A relationship.

### Design Decision

Use:

- Abstract `Vehicle` class.
- `Car`, `Motorcycle` and `Truck` as derived classes.

---

# Q02 — Composition and Object Relationships

**Topic:** Composition vs Association

**Status:** Answered and reviewed

### Question

How should we model these relationships?

- A ParkingLot has multiple ParkingFloors.
- A ParkingFloor has multiple ParkingSpots.
- A ParkingSpot accommodates a Vehicle.

Should Vehicle reference ParkingSpot, or should ParkingSpot reference Vehicle?

### My Answer

Since a parking lot has many parking floors, it is good to model this as composition.

A ParkingLot class will have a collection of ParkingFloor objects.

Similarly, a ParkingFloor will have a collection of ParkingSpot objects.

A parking lot can also have a vehicle.

I was unsure whether:

- A Vehicle should have an attribute denoting its ParkingSpot.
- Or a ParkingSpot should have a Vehicle.

### Evaluation

The composition relationships were correctly identified.

Recommended initial relationship:

- ParkingLot contains ParkingFloors.
- ParkingFloor contains ParkingSpots.
- ParkingSpot maintains a reference to its currently parked Vehicle.

The Vehicle exists independently of the ParkingSpot.

There is no need to maintain duplicate bidirectional references unless a genuine requirement justifies them.

### Concepts Learned

- Composition represents ownership and lifecycle relationships.
- Association represents relationships between independently existing objects.
- Physical containment does not automatically mean composition.
- Avoid unnecessary bidirectional references.
- Avoid duplicating information when it can be derived from an existing relationship.

### Design Decision

```text
ParkingLot
    |
    | Contains multiple
    |
ParkingFloor
    |
    | Contains multiple
    |
ParkingSpot
    |
    | References currently parked vehicle
    |
Vehicle
```

---

# Q03 — Abstract Class vs Interface

**Topic:** Choosing between Abstract Class and Interface

**Status:** Answered and reviewed

### Question

Suppose we have:

- Vehicle: Car, Motorcycle and Truck.
- IPricingStrategy: Hourly and Daily pricing.

Why would you choose an abstract class for Vehicle but an interface for PricingStrategy?

### My Answer

I chose the shared-state option.

Since we are designing a parking booking system, vehicles have some shared implementation, such as getting vehicle registration, and shared state, such as registration number.

There is also a contract enforced for the Car, Motorcycle and Truck classes.

In the case of PricingStrategy, there is no saved state. I considered this an elimination.

### Evaluation

The main reasoning was correct, but two corrections were necessary.

**Correction 1: Parking duration does not belong to Vehicle.**

Vehicle information:
- Registration number.
- Vehicle type.

Parking session information:
- Entry time.
- Exit time.
- Parking fee.

A vehicle can enter the parking lot multiple times. Each visit represents a separate parking session.

**Correction 2: An interface does not mean stateless behaviour.**

A pricing strategy can have configuration or state, such as an hourly rate or daily rate.

The reason for choosing an interface is to define a common contract and allow different pricing implementations to be interchangeable.

### Concepts Learned

- Abstract classes are useful for shared state and implementation.
- Interfaces define contracts and interchangeable capabilities.
- Interfaces can have default implementations in modern C#.
- An interface does not necessarily mean stateless behaviour.
- Separate an entity's identity from information belonging to an individual transaction or session.

### Design Decision

| Component | Design |
|---|---|
| Vehicle | Abstract class |
| Car | Concrete derived class |
| Motorcycle | Concrete derived class |
| Truck | Concrete derived class |
| IPricingStrategy | Interface |
| HourlyPricingStrategy | Implementation |
| DailyPricingStrategy | Implementation |

---

# Q04 — ParkingSpot Responsibilities and SRP

**Topic:** Single Responsibility Principle and Entity vs Service

**Status:** Answered and reviewed

### Question

Should ParkingSpot itself be responsible for deciding whether a vehicle is compatible with it?

Or should another class manage parking spot occupancy and compatibility?

### My Answer

I think a ParkingSpot object should only contain information regarding the parking spot, such as:

- Parking floor.
- Parking lot name.
- Parking floor and parking spot identification.
- Numbering information.
- Vehicle registration number.

I think it should just contain information, and another class should manage parking spot occupancy, entry, exit timing and everything.

### Evaluation

The instinct to separate spot information from the overall parking workflow was correct.

However, moving all occupancy management outside ParkingSpot would make it a passive data container.

A ParkingSpot should maintain its own local state and enforce its own occupancy rules.

### Recommended Responsibilities

**ParkingSpot**

- Spot identification.
- Spot number.
- Spot type.
- Occupancy state.
- Currently parked vehicle.
- Parking and releasing a vehicle.
- Local compatibility validation.

**ParkingService**

- Find a suitable available spot.
- Coordinate vehicle allocation.
- Coordinate entry and exit workflows.
- Generate parking tickets.
- Invoke pricing calculation.

**ParkingTicket**

- Entry time.
- Exit time.
- Parking session information.
- Parking fee information.

### Concepts Learned

- SRP means one coherent responsibility, not one property or one method.
- Domain entities can own state and enforce their own business rules.
- Services coordinate operations involving multiple objects.
- Avoid unnecessary duplication of information.
- Separate local entity behaviour from application workflows.

### Design Direction

Keep ParkingSpot responsible for its own occupancy.

Keep the overall parking workflow in a separate service.

---

# Q05 — Coordinating Parking Operations

**Topic:** Class Responsibilities and Separation of Concerns

**Status:** Pending answer

### Question

Suppose a Car wants to enter the parking lot.

The system must:

1. Find an available compatible spot.
2. Allocate that spot.
3. Generate a parking ticket.

Which class should coordinate these three operations?

**Option A:** ParkingSpot

**Option B:** ParkingFloor

**Option C:** ParkingLot

**Option D:** A separate ParkingService

Choose one and explain briefly why.

### My Answer

Pending.

### Evaluation

Pending.

### Concepts Learned

Pending.

---

# Learning Notes and Important Principles

1. Use inheritance for meaningful IS-A relationships.
2. Use composition for strong ownership relationships.
3. Use association for relationships between independently existing objects.
4. Abstract classes are useful for shared state and implementation.
5. Interfaces support interchangeable contracts.
6. Keep entity responsibilities cohesive.
7. Separate entity behaviour from workflows that coordinate multiple entities.
8. Avoid unnecessary duplication of state.
9. Do not introduce abstractions or design patterns without a genuine requirement.

---

# Next Learning Milestone

Complete Q05.

Then:

1. Finalize the initial domain class responsibilities.
2. Consolidate the Parking Lot domain model.
3. Update DESIGN_NOTES.md with the finalized decisions.
4. Update REQUIREMENTS.md where necessary.
5. Begin implementing the first C# domain classes.

**Learning philosophy:** Understand the concept, reason about the design, discuss trade-offs, then implement. Avoid unnecessary theoretical depth that does not contribute to the current project or learning objective.