# Software Design Analysis - Laptop Rental System

## Project Overview
This project simulates a university device lending system. The primary goal of this software design was to create a maintainable and logical structure that mirrors real-world object relationships.

## Class Design Process & Decisions

When analyzing the requirements for a rental system, I identified three core responsibilities:
1.  **Data Representation:** Representing the physical objects.
2.  **User Representation:** Representing the actors in the system.
3.  **Logic Management:** Handling the operations and business rules.

Based on this analysis, I designed the following classes:

### 1. Designing the `Device` Class (The Object)
* **Abstraction:** I decided to abstract the physical devices (laptops, tablets) into a single class named `Device`.
* **Encapsulation:** Instead of public fields, I used **Properties** (`Brand`, `Model`, `Id`) to encapsulate the data. This ensures that in the future, if validation logic is needed (e.g., ID cannot be negative), it can be easily added to the property setters without breaking the code.
* **State Management:** I introduced the `IsRented` property to track the state of the object. This eliminates the need for a complex external tracking system for this scale of application.

### 2. Designing the `Student` Class (The Actor)
* For the scope of this project, I modeled the `Student` with minimal identifying attributes (`StudentNumber`, `FullName`).
* **Design Choice:** I chose to keep the `Student` class independent of the `Device` class. A student exists regardless of whether they rent a device or not. The association happens only during the rental process.

### 3. Designing the `RentalManager` Class (The Controller)
* **Separation of Concerns:** Following the "Single Responsibility Principle", I decided that the `Program` class (UI) should not handle the business logic. Therefore, I designed a separate `RentalManager` class.
* **Responsibility:** This class acts as a bridge between the data (Device list) and the user interface. It manages the lifecycle of the objects (Creation, Modification/Renting, Deletion).
* **Portability:** By isolating the logic in `RentalManager`, this system can easily be migrated from a Console Application to a Web or Mobile API in the future without changing the core logic.

## Conclusion
The class architecture was designed to be modular and extendable. The separation between the Data Model (`Device`, `Student`) and the Business Logic (`RentalManager`) creates a clean structure that is easy to understand and maintain.
