1. # Introduction

# What is Architectural Pattern?
Architectural patterns are high-level, reusable designs that help structure and organize software systems. They provide solutions to common design problems and promote best practices. Here's a summary of some key architectural patterns:

## MVC (Model-View-Controller):

Separates an application into three interconnected components: Model (data and logic), View (user interface), and Controller (handles user input).
Promotes separation of concerns, making the code more maintainable and scalable.
Commonly used in web applications.

## MVP (Model-View-Presenter):

Similar to MVC but places more responsibility on the Presenter to handle user input and coordinate actions between the Model and View.
Often used in desktop and mobile applications.

## MVVM (Model-View-ViewModel):

Designed for applications with rich user interfaces.
Splits the View into two parts: the actual view and the ViewModel, which exposes the data and actions to the view.
Widely used in modern web and mobile app development.

## Layered Architecture:

Divides an application into multiple layers, each responsible for a specific set of tasks.
Common layers include Presentation (UI), Business Logic, and Data Access.
Promotes maintainability, flexibility, and separation of concerns.

## Microservices:

Decomposes a monolithic application into small, independent services that communicate via APIs.
Offers scalability, fault isolation, and flexibility but requires additional complexity in terms of service orchestration and management.

## Serverless Architecture:

Runs code in response to events without the need to manage servers.
Cloud providers like AWS Lambda and Azure Functions offer serverless platforms.
Ideal for event-driven, highly scalable applications.

## Event-Driven Architecture:

Components communicate by producing and consuming events.
Promotes loose coupling and flexibility in distributed systems.
Often used in real-time applications and systems integration.

## Hexagonal Architecture (Ports and Adapters):

Focuses on the application's core business logic and isolates it from external interfaces.
Allows plugging in different adapters for external systems and databases.
Enhances testability and maintainability.

## Repository Pattern:

Provides a consistent API for accessing data from various data sources (e.g., databases, APIs).
Encapsulates the data access logic.
Promotes abstraction and testability.

## CQRS (Command Query Responsibility Segregation):

Separates the read (query) and write (command) operations for data.
Allows optimizing the data model for each operation type.
Used in systems with complex data requirements.

## Blockchain Architecture:

Utilizes distributed ledger technology to create immutable, decentralized systems.
Ideal for applications that require transparency, security, and trust.

## Space-Based Architecture:

Distributes data and processes across multiple nodes or spaces.
Commonly used for scalable and real-time applications.

These architectural patterns offer various solutions to address different aspects of software design and development, such as scalability, maintainability, flexibility, and performance. 




