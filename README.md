# LLD Masterclass with Real-World Projects

A practical, project-driven journey to mastering **Object-Oriented Programming, Low-Level Design (LLD), SOLID principles, Design Patterns, and Concurrency using C# and .NET.**

The goal of this repository is not just to learn design patterns or prepare for interviews. It is to develop the engineering skills required to design, implement, evaluate and evolve maintainable software systems.

This repository is intended for developers preparing for **SDE-2 / SDE-3 interviews**, improving their software design skills, and building the engineering judgement required for senior engineering and startup technology leadership roles.

---

## 🎯 Learning Objectives

Through practical projects and focused engineering exercises, this course covers:

- Object-Oriented Programming (OOP) and Domain Modelling.
- SOLID principles and clean code.
- All 23 Gang of Four (GoF) Design Patterns.
- Low-Level Design and object relationships.
- Data structures and algorithms applied to real systems.
- Multithreading, asynchronous programming and concurrency.
- Thread safety, race conditions, locking and synchronization.
- Database transactions and concurrency control.
- Resilient application design and failure handling.
- Distributed coordination and system-level engineering trade-offs.

**Learning philosophy:** Understand the problem → Reason about the design → Evaluate alternatives → Implement → Review → Improve.

Design patterns are introduced when they solve a genuine design problem, not simply to increase pattern coverage.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| C# | Primary programming language |
| .NET 11 | Application framework |
| Visual Studio 2026 | Development IDE |
| ASP.NET Core Web API | API development in relevant projects |
| SQL Server | Relational database |
| Entity Framework Core | Data access and ORM |
| Redis | Caching and distributed coordination |
| Git | Version control |
| GitHub | Source code and learning documentation |

Additional technologies such as messaging systems and background processing tools will be introduced when required by the projects.

The course starts with core C# domain modelling and progressively introduces infrastructure.

---

## 📚 Learning Roadmap

The course follows six practical projects, supported by smaller engineering exercises.

### Project 01 — Parking Lot Management System

**Level:** Beginner / Foundation

**Primary focus:** OOP, Domain Modelling and SOLID.

Topics:
- Classes, objects and encapsulation.
- Abstraction, inheritance and polymorphism.
- Abstract classes and interfaces.
- Composition and association.
- SOLID principles.
- Factory, Strategy, State and Observer patterns.
- Basic concurrency and resource allocation.

Key features:
- Multiple parking floors.
- Multiple vehicle and parking spot types.
- Automatic parking allocation.
- Parking ticket generation.
- Parking fee calculation.
- Payment and spot release.
- Prevention of double allocation.

### Project 02 — Multi-Tenant Rate Limiter

**Level:** Intermediate

**Primary focus:** Data structures, algorithms and concurrency.

Topics:
- Token Bucket.
- Leaky Bucket.
- Sliding Window.
- Strategy and Factory Method.
- ConcurrentDictionary.
- Interlocked.
- Thread safety and synchronization.
- Time-based expiration and cleanup.
- Per-tenant rate limiting.

### Project 03 — Notification and Alerting Engine

**Level:** Intermediate

**Primary focus:** Asynchronous processing and resilience.

Topics:
- Observer.
- Adapter.
- Decorator.
- Template Method.
- Chain of Responsibility.
- Producer-consumer architecture.
- Async/await and background workers.
- Retry and exponential backoff.
- Backpressure and priority queues.
- Idempotency and failure handling.
- Provider fallback mechanisms.

### Project 04 — Flash-Sale Inventory and Checkout

**Level:** Intermediate / Advanced

**Primary focus:** Transaction management and business consistency.

Topics:
- State.
- Strategy.
- Command.
- Builder.
- Specification.
- Repository and Unit of Work.
- Inventory reservation.
- Overselling prevention.
- Optimistic and pessimistic concurrency.
- Database transactions.
- Idempotent checkout.
- Payment failure handling.

### Project 05 — Audit-Ready Expense Sharing System (Splitwise)

**Level:** Advanced

**Primary focus:** Complex domain modelling and financial correctness.

Topics:
- Strategy and Command.
- Expense splitting algorithms.
- Equal, exact, percentage and share-based splits.
- Balance calculations.
- Debt simplification.
- Financial precision using decimal.
- Immutable ledger entries.
- Auditability and event-driven concepts.
- Concurrent financial operations.

### Project 06 — High-Concurrency Ticket Booking System (BookMyShow)

**Level:** Advanced

**Primary focus:** Advanced concurrency and distributed coordination.

Topics:
- State.
- Strategy.
- Facade.
- Proxy.
- Mediator.
- Temporary seat reservations.
- Reservation expiration.
- Race conditions.
- Distributed locking and coordination.
- Payment gateway failures.
- Webhook handling.
- Booking consistency.

---

## 🔬 Additional Engineering Exercises

Smaller exercises will complement the six main projects.

| Exercise | Learning focus |
|---|---|
| Thread-safe LRU/LFU Cache with TTL | Data structures, eviction and concurrency |
| Deadlock demonstrations | Locking and deadlock prevention |
| Producer-consumer worker queue | Async processing and synchronization |
| Background task scheduler | Task scheduling and cancellation |
| Concurrent collection comparisons | Thread safety and performance |

These exercises focus on specific engineering concepts without requiring another complete business application.

---

## 🧠 Design Pattern Curriculum

All 23 Gang of Four design patterns will be studied.

### Creational Patterns
- Singleton
- Factory Method
- Abstract Factory
- Builder
- Prototype

### Structural Patterns
- Adapter
- Bridge
- Composite
- Decorator
- Facade
- Flyweight
- Proxy

### Behavioral Patterns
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

Additional enterprise and architectural patterns will be covered where relevant:

- Repository
- Unit of Work
- Specification
- Dependency Injection
- CQRS
- Domain Events
- Outbox Pattern

---

## ⚙️ Concurrency Curriculum

Concurrency is progressively integrated into the projects.

Topics include:

- Processes and threads.
- Synchronous vs asynchronous programming.
- Task Parallel Library (TPL).
- Race conditions.
- Thread safety.
- Critical sections.
- lock and Monitor.
- SemaphoreSlim.
- Mutex.
- Interlocked.
- Concurrent collections.
- Deadlocks and prevention.
- Optimistic and pessimistic locking.
- Database isolation levels.
- Distributed coordination.

---

## 🏗️ Repository Structure

```text
lld-masterclass/
│
├── docs/
│   ├── 00-learning-roadmap/
│   │   └── LEARNING_ROADMAP.md
│   │
│   ├── 01-parking-lot/
│   │   ├── REQUIREMENTS.md
│   │   ├── DESIGN_NOTES.md
│   │   └── CLASSROOM_QUESTION_TRACKER.md
│   │
│   ├── 02-notification-system/
│   ├── 03-ecommerce/
│   ├── 04-splitwise/
│   └── 05-bookmyshow/
│
├── src/
│   └── ParkingLot/
│       ├── ParkingLot.Console/
│       └── ParkingLot.Domain/
│
├── .gitignore
├── Directory.Build.props
├── global.json
├── LLDMasterclass.slnx
└── README.md
```

The `src` directory contains implementation code, while `docs` contains requirements, design decisions, learning notes and classroom progress.

Each project will have its own documentation and implementation as the course progresses.

---

## 📈 Course Progress

This is an actively developed learning repository. The roadmap represents the intended curriculum, not completed implementation.

| Project / Area | Status |
|---|---|
| Repository and development environment | Completed |
| Learning roadmap | Defined |
| Project 01 — Parking Lot | In progress |
| Project 02 — Rate Limiter | Planned |
| Project 03 — Notification Engine | Planned |
| Project 04 — Inventory and Checkout | Planned |
| Project 05 — Expense Sharing | Planned |
| Project 06 — Ticket Booking | Planned |
| Additional concurrency exercises | Planned |

### Current Learning Progress — Parking Lot

Completed:
- Initial requirements identification.
- Vehicle modelling: inheritance vs enum.
- Composition and association.
- Abstract class vs interface.
- Initial design responsibility discussions.

Currently working on:
- Defining class responsibilities.
- Finalizing the initial domain model.
- Moving towards C# implementation.

The classroom question tracker preserves the questions, answers, corrections and design reasoning throughout the learning journey.

---

## 🚀 How to Use This Repository

This repository can be used as a self-paced LLD learning course.

### 1. Prerequisites

Recommended knowledge:

- Basic C# programming.
- Classes and objects.
- Basic .NET development.
- Familiarity with Git and command-line tools.

Recommended development environment:

- Windows.
- Visual Studio 2026 or a compatible C# IDE.
- .NET SDK 11.0.101.
- Git.

### 2. Clone the Repository

```bash
git clone https://github.com/rjn0n1/LLD-MasterClass-with-projects.git

cd LLD-MasterClass-with-projects
```

### 3. Verify the .NET SDK

```bash
dotnet --version
```

The repository uses `global.json` to select the intended SDK version.

### 4. Open the Solution

Open:

```text
LLDMasterclass.slnx
```

in Visual Studio.

### 5. Start Learning

Recommended sequence:

1. Read `docs/00-learning-roadmap/LEARNING_ROADMAP.md`.
2. Start with Project 01 — Parking Lot.
3. Read `REQUIREMENTS.md` to understand the business problem.
4. Read `DESIGN_NOTES.md` to understand the design decisions.
5. Follow the project implementation.
6. Attempt the classroom questions in `CLASSROOM_QUESTION_TRACKER.md`.
7. Continue to the next project after completing the learning objectives.

### 6. Build and Run

From the repository root:

```bash
dotnet build LLDMasterclass.slnx
```

Run the Parking Lot console application:

```bash
dotnet run --project src/ParkingLot/ParkingLot.Console/ParkingLot.Console.csproj
```

---

## 👨‍💻 Who Should Use This Repository?

This repository is useful for:

- Developers preparing for SDE-2 and SDE-3 interviews.
- C# and .NET developers improving their design skills.
- Developers learning SOLID and GoF design patterns through practical examples.
- Engineers wanting to understand concurrency and thread safety.
- Developers preparing for real-world system design responsibilities.
- Anyone interested in becoming a stronger software architect or technical leader.

---

## 🤝 Learning and Contributions

This repository is primarily a structured learning journey, but developers are welcome to explore it, raise issues and suggest improvements.

Possible contributions:

- Alternative design implementations.
- Better explanations of design trade-offs.
- Improvements to existing projects.
- Additional examples of design patterns.
- Concurrency scenarios and solutions.
- Corrections to documentation or implementation.

When proposing a different design, explain the problem it solves and its trade-offs rather than simply introducing another pattern.

---

## 📌 Important Learning Philosophy

The purpose is not to build the largest possible application or use every available design pattern.

The purpose is to understand:

- Why a particular design is chosen.
- What problem it solves.
- What alternatives exist.
- What trade-offs are involved.
- How the design behaves under concurrency and failures.
- How it can evolve as requirements change.

**Good software design is not about using more patterns. It is about making better engineering decisions.**

---

## 📄 License

This repository is intended for educational and learning purposes.

A formal license can be added when the repository's sharing and reuse terms are finalized.

---

**Repository:** [LLD MasterClass with Projects](https://github.com/rjn0n1/LLD-MasterClass-with-projects)

**Learning in progress — One project, one concept, one engineering decision at a time.**