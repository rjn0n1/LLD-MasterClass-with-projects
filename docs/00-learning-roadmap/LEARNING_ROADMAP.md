# LLD Masterclass — Learning Roadmap

## 1. Learning Objectives

Build strong practical expertise in:

- Object-Oriented Programming and Domain Modelling
- Low-Level Design (LLD)
- SOLID principles
- Gang of Four (GoF) Design Patterns
- C# and .NET engineering
- Concurrency and multithreading
- Data structures and algorithms used in real systems
- Transaction management and consistency
- Resilient and distributed system design

**Target:** SDE-2 / SDE-3 engineering interviews and practical startup technology leadership.

## 2. Technology Stack

- Language: C#
- Framework: .NET 11
- IDE: Visual Studio 2026
- Database: SQL Server
- ORM: Entity Framework Core
- API: ASP.NET Core Web API
- Cache: Redis when required
- Messaging: Introduced when relevant
- Version control: Git

## 3. Learning Approach

Use a progressive, balanced implementation approach.

### Stage 1 — Core Design
- Domain modelling
- Classes, interfaces and abstract classes
- Encapsulation, abstraction, inheritance and polymorphism
- Composition
- SOLID
- Design patterns

### Stage 2 — In-Memory Engineering
- Data structures and algorithms
- Thread safety
- Synchronization
- Race conditions
- Asynchronous programming
- Concurrent collections

### Stage 3 — Persistence and APIs
- SQL Server
- EF Core
- Database transactions
- Optimistic and pessimistic concurrency
- ASP.NET Core Web API

### Stage 4 — Distributed Engineering
- Redis
- Message queues
- Multiple application instances
- Distributed coordination
- Idempotency
- Resilience and failure handling

Not every project must implement every stage. Complexity should be introduced only when it provides meaningful learning.

## 4. Six-Project Learning Roadmap

### Project 01 — Parking Lot Management System
Level: Beginner / Foundation

Focus:
- OOP and domain modelling
- SOLID
- Inheritance and composition
- Abstract classes and interfaces
- Factory, Strategy, State and Observer
- Basic concurrency and resource allocation

Scope boundary: Keep it focused on domain design and core behaviour. Avoid unnecessary production infrastructure.

### Project 02 — Multi-Tenant Rate Limiter
Level: Intermediate

Focus:
- Token Bucket
- Leaky Bucket
- Sliding Window
- Strategy and Factory Method
- Thread safety
- ConcurrentDictionary
- Interlocked
- Synchronization and locking
- TTL and background cleanup
- Per-tenant policies

### Project 03 — Notification and Alerting Engine
Level: Intermediate

Focus:
- Observer
- Adapter
- Decorator
- Template Method
- Chain of Responsibility
- Async processing
- Producer-consumer queues
- Backpressure
- Retry and exponential backoff
- Idempotency
- Dead-letter handling
- Provider failover

### Project 04 — Flash-Sale Inventory and Checkout
Level: Intermediate / Advanced

Focus:
- State
- Strategy
- Command
- Builder
- Specification
- Repository and Unit of Work
- Inventory reservation
- Overselling prevention
- Database transactions
- Optimistic and pessimistic concurrency
- Idempotent checkout
- Payment failure handling

### Project 05 — Audit-Ready Expense Sharing
Level: Advanced

Focus:
- Strategy
- Command
- Domain modelling
- Financial calculations using decimal
- Immutable ledger entries
- Auditability
- Balance calculation
- Debt simplification
- Event-driven concepts
- Concurrent financial operations

### Project 06 — High-Concurrency Ticket Booking
Level: Advanced

Focus:
- State
- Strategy
- Facade
- Proxy
- Mediator
- Temporary reservations
- Reservation expiry
- Race conditions
- Distributed coordination
- Payment gateway failures
- Webhook handling
- Consistency across services

## 5. Additional Focused Engineering Exercises

These are smaller exercises rather than full projects:

1. Thread-safe LRU/LFU Cache with TTL.
2. Deadlock demonstration and prevention.
3. Custom producer-consumer worker queue.
4. Background task scheduling.
5. Concurrent collection comparisons.
6. Synchronization primitive comparisons.

## 6. Design Pattern Curriculum

Study all 23 GoF patterns.

Creational:
- Singleton
- Factory Method
- Abstract Factory
- Builder
- Prototype

Structural:
- Adapter
- Bridge
- Composite
- Decorator
- Facade
- Flyweight
- Proxy

Behavioral:
- Chain of Responsibility
- Command
- Interpreter
- Iterator
- Mediator
- Memento
- Observer
- State
- Strategy
- Template Method
- Visitor

Also study relevant enterprise patterns:
- Repository
- Unit of Work
- Specification
- Dependency Injection
- CQRS
- Domain Events
- Outbox

Patterns must be used because they solve actual design problems, not merely to increase pattern coverage.

## 7. Concurrency Curriculum

Progressively cover:

- Processes and threads
- Synchronous versus asynchronous programming
- Task and TPL
- Race conditions
- Thread safety
- Critical sections
- lock and Monitor
- SemaphoreSlim
- Mutex
- Interlocked
- Concurrent collections
- Deadlocks
- Optimistic and pessimistic locking
- Database isolation levels
- Distributed coordination

## 8. Learning Methodology

Every meaningful topic follows this process:

1. Understand the problem.
2. Attempt to reason about a solution.
3. Discuss design alternatives.
4. Evaluate trade-offs and failure scenarios.
5. Agree on the design.
6. Implement in C#.
7. Review the implementation critically.
8. Document important concepts and decisions.

The learning should remain interactive. The learner should attempt answers and make design decisions before receiving the complete solution.

## 9. Career Preparation

SDE-2:
- Clean code
- OOP and SOLID
- Design patterns
- Practical LLD
- Problem-solving

SDE-3:
- Concurrency
- Transaction consistency
- Scalability
- Failure handling
- Architectural trade-offs

Startup CTO:
- System architecture
- Reliability
- Security
- Cloud and deployment
- Observability
- Cost and engineering trade-offs
- Technical decision-making

LLD projects are one part of CTO preparation, not the entire preparation.

## 10. Current Status

Current project: Parking Lot Management System.

Next lesson: Object-Oriented Domain Modelling.

Before implementation, explore entities, responsibilities, inheritance, composition, abstract classes and interfaces.

The first objective is to learn how to think about a domain before writing classes.