# Elevator Control & Scheduling Simulation System

A distributed, multi-elevator simulation system developed in Java, featuring UDP-based subsystem communication, request scheduling, fault handling, passenger capacity management, and real-time graphical monitoring.

**Carleton University | Computer Systems Engineering | SYSC 3303 | Winter 2024**

![Java](https://img.shields.io/badge/Java-Programming-orange)
![UDP](https://img.shields.io/badge/UDP-Networking-blue)
![UML](https://img.shields.io/badge/UML-System%20Design-purple)
![JUnit](https://img.shields.io/badge/JUnit-Testing-green)
![Git](https://img.shields.io/badge/Git-Version%20Control-red)

## Table of Contents

- [Project Overview](#project-overview)
- [Project Objectives](#project-objectives)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Individual Contributions](#individual-contributions)
- [Development Iterations](#development-iterations)
- [Engineering Diagrams](#engineering-diagrams)
- [Testing and Fault Handling](#testing-and-fault-handling)
- [Repository Structure](#repository-structure)
- [Installation and Execution](#installation-and-execution)
- [Skills Demonstrated](#skills-demonstrated)
- [Project Attribution](#project-attribution)

## Project Overview

This project simulates the operation of a distributed elevator control system responsible for processing passenger requests, coordinating multiple elevators, managing system faults, and monitoring operational performance.

The system was developed collaboratively over five incremental iterations, progressing from basic elevator functionality to distributed subsystem communication, fault management, scalability, and graphical performance monitoring.

The final implementation integrates elevator, floor, and scheduler subsystems with a graphical user interface that displays operational information in real time.

## Project Objectives

- Design and implement a distributed elevator simulation using Java.
- Establish communication between independent subsystems using UDP.
- Coordinate passenger requests across multiple elevators.
- Implement fault handling and request redistribution mechanisms.
- Support elevator capacity management and system scalability.
- Visualize elevator operations and performance metrics through a graphical interface.
- Apply iterative development, software testing, and engineering documentation practices.

## Key Features

| Feature | Description |
|---|---|
| Elevator Simulation | Models elevator movement, passenger transportation, and operational states. |
| Request Scheduling | Processes floor requests and assigns them to elevators. |
| Distributed Communication | Uses UDP and message serialization for subsystem communication. |
| Fault Handling | Simulates hard faults and temporary door malfunctions. |
| Request Redistribution | Reassigns requests when an elevator experiences a hard fault. |
| Capacity Management | Models passenger capacity constraints. |
| Scalability | Supports a configurable number of elevators. |
| Real-Time Monitoring | Displays elevator location, passenger count, door status, faults, and performance metrics. |
| Software Testing | Includes component-level test classes and output validation. |

## Technology Stack

| Technology | Application |
|---|---|
| Java | Object-oriented programming and simulation development |
| UDP | Distributed subsystem communication |
| Serialization | Message encoding and decoding |
| JUnit | Software testing |
| UML | System architecture and behavioural modelling |
| IntelliJ IDEA | Java development environment |
| Git and GitHub | Version control and collaborative development |

## System Architecture

The system consists of interconnected subsystems responsible for request generation, scheduling, elevator operations, and graphical monitoring.

```mermaid
flowchart TD
    A[Passenger Requests] --> B[Floor Subsystem]
    B <-->|UDP Communication| C[Scheduler Subsystem]
    C <-->|UDP Communication| D[Elevator Subsystem]
    E[Elevator Manager] --> D
    E --> F[GUI Updater]
    F --> G[Elevator User Interface]
```

*Simplified conceptual representation of the system architecture.*

### System Components

| Component | Responsibility |
|---|---|
| Floor.java | Reads passenger requests and communicates with the scheduler. |
| Scheduler.java | Coordinates elevator assignments, request dispatching, and fault handling. |
| Elevator.java | Simulates elevator movement, operational states, and passenger transportation. |
| Message.java | Supports message serialization and deserialization for UDP communication. |
| ElevatorManager.java | Manages elevator instances and retrieves operational information. |
| ElevatorGUIUpdater.java | Updates graphical monitoring information in real time. |
| ElevatorUserInterface.java | Displays elevator states, faults, passenger counts, and performance metrics. |
| Requests.txt | Provides simulation input requests. |

## Individual Contributions

**Alameen Alliu — Computer Systems Engineering**

Contributed to the design, implementation, integration, and documentation of the system across all five development iterations.

| Iteration | Individual Contribution |
|---|---|
| Iteration 1 | Developed the Elevator class and contributed to foundational elevator simulation functionality. |
| Iteration 2 | Contributed to the implementation of the Elevator subsystem. |
| Iteration 3 | Contributed to UDP communication integration between system components. |
| Iteration 4 | Contributed engineering diagrams and technical system modelling. |
| Iteration 5 | Co-developed the graphical user interface and real-time GUI updater. |

### Contribution Highlights

- Implemented Java-based elevator simulation components using object-oriented programming principles.
- Contributed to distributed subsystem integration through UDP communication.
- Produced engineering diagrams supporting system design and documentation.
- Collaborated on a graphical interface for monitoring elevator states, passenger counts, door status, faults, and performance metrics.
- Participated in collaborative, iterative software development using Git and GitHub.

The repository's historical iteration documentation provides additional details regarding individual and team responsibilities.

## Development Iterations

The project followed an incremental development approach across five iterations.

| Iteration | Development Focus |
|---|---|
| [Iteration 1](Iteration1/) | Foundational elevator simulation and system components |
| [Iteration 2](Iteration2/) | Subsystem implementation and integration |
| [Iteration 3](Iteration3/) | UDP communication and scheduling integration |
| [Iteration 4](Iteration4/) | Fault handling and operational state timing |
| [Iteration 5](Iteration5/) | Capacity management, scalability, and graphical monitoring |

The original iteration folders have been preserved to demonstrate the progression of the system throughout its development lifecycle.

## Engineering Diagrams

The project includes multiple engineering diagrams documenting its structure, communication, behaviour, and operational timing.

### Class Diagram

![Class Diagram](Iteration5/ClassDiagram.png)

### Sequence Diagram

![Sequence Diagram](Iteration5/SequenceDiagram.png)

### State Diagram

![State Diagram](Iteration5/StateDiagram.png)

### Timing Diagram

![Timing Diagram](Iteration5/TimingDIagram.png)

## Testing and Fault Handling

### Software Testing

The final iteration includes three test classes:

| Test File | Testing Scope |
|---|---|
| ElevatorTest.java | Elevator component functionality |
| MessageTest.java | Message component functionality |
| SchedulerTest.java | Scheduler component functionality |

The original project documentation also describes output validation through printed simulation results.

### Fault Handling

The system models two categories of operational faults.

**Hard Faults**

- The affected elevator becomes unavailable.
- The scheduler redistributes requests to other elevators.

**Soft Faults**

- Temporary door malfunctions are simulated.
- Door opening and closing durations are increased to represent degraded operation.

These scenarios demonstrate the team's approach to fault-tolerant system design and operational reliability.

## Repository Structure

```text
elevator-control-simulation/
├── Iteration1/
├── Iteration2/
├── Iteration3/
├── Iteration4/
├── Iteration5/
│   ├── ClassDiagram.png
│   ├── Elevator.java
│   ├── ElevatorGUIUpdater.java
│   ├── ElevatorManager.java
│   ├── ElevatorTest.java
│   ├── ElevatorUserInterface.java
│   ├── Floor.java
│   ├── Message.java
│   ├── MessageTest.java
│   ├── Requests.txt
│   ├── Scheduler.java
│   ├── SchedulerTest.java
│   ├── SequenceDiagram.png
│   ├── StateDiagram.png
│   ├── TimingDIagram.png
│   ├── UI
│   └── readme.md
└── README.md
```

## Installation and Execution

The following instructions are based on the original academic project documentation.

### Prerequisites

- Java Development Kit (JDK)
- IntelliJ IDEA or a compatible Java IDE
- JUnit configured for running the test classes
- Git (optional)

### Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/Alameen3010/elevator-control-simulation.git
   ```

2. Navigate to the `Iteration5` directory.
3. Create a Java project in IntelliJ IDEA.
4. Place the Java source files in the project's `src` directory.
5. Place `Requests.txt` in the project root directory.
6. Exclude the `UI` template file from compilation.
7. Configure JUnit dependencies if running the test classes.

### Execution

According to the original Iteration 5 documentation, run the following components in order:

1. ElevatorManager
2. Scheduler
3. Floor

### Scalability

The number of elevators can be configured by updating the corresponding values in the Scheduler, ElevatorManager, and ElevatorUserInterface classes.

> This repository preserves the original 2024 academic implementation. Compatibility with current Java environments and successful execution have not yet been revalidated.

## Skills Demonstrated

- Object-oriented programming
- Distributed systems engineering
- Network communication
- Systems integration
- Software development lifecycle
- Requirements-driven development
- Graphical user interface development
- Operational performance monitoring
- Engineering modelling and documentation
- Software testing
- Fault-tolerant system design
- Collaborative version control

## Project Attribution

This project was developed as a collaborative academic engineering project for SYSC 3303 at Carleton University during the Winter 2024 semester.

### Project Team

- Alameen Alliu
- Taran Basati
- Rozba Hakam
- Ilyes Outaleb
- Ali Zaid

The system's overall functionality represents the collective work of the project team. Individual contributions are identified separately in this README and the original iteration documentation.

This portfolio README was prepared retrospectively to document the project's technical scope, development process, and individual contributions.

---

**Alameen Alliu**

Computer Systems Engineering Graduate | Carleton University

[GitHub Profile](https://github.com/Alameen3010)
