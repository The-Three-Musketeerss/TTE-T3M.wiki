# Project architecture documentation

## Architecture type: Three-Layer Architecture.
This project follows the Three-Layer Architecture, a structured approach that separates concerns into three distinct layers:

**1. Presentation Layer (API Layer)**
This layer is responsible for handling HTTP requests, validation, and responses. It interacts only with the `Application Layer` to process the business logic.

**2. Application Layer (Business Logic Layer)**
This layer acts as an intermediary between the `Presentation Layer` and the `Infrastructure Layer`. It defines interfaces and ensures that business rules are properly applied before interacting with the database.

**3. Infrastructure Layer (Data Access Layer)**
This layer is responsible for persisting and retrieving data through repositories and DbContext.

## Complementary Projects (Support Layers)

In addition to the three core layers, this solution includes additional supporting projects that enhance the overall maintainability, testability, and development experience:

**4. Tests**
Contains unit tests for controllers and services. Helps ensure correctness, catch regressions early, and enforce expected behavior.

**5. Seeding**
Contains logic to populate the database with initial data, typically used during development or initial deployment. This project is intended to be executed once.

**6. Commons**
Provides shared logic, constants, utilities, and environment-based configuration used across other layers. It helps reduce duplication and centralize shared behavior.

## Why this architecture?
- **Separation of concerns:** Each layer has a distinct responsibility, improving maintainability.
- **Maintainability:** A well-structured project that is easier to read and collaborate on.
- **Flexibility:** The database can be changed without modifying the core business logic.

## Diagram
![backend architecture](https://github.com/user-attachments/assets/e6ad6a8e-c1ea-497c-9294-1bf9a1b25a46)
