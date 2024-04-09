# Group-5-SYSC3303
Designing and implementing  an elevator simulator system 

April 9, 2024 

SYSC 3303 - Project Group 5 - Iteration 5

------------------------------------------------------------------------------------------------------
Group members and tasks:

Iteration 1:
Alameen Alliu ([REDACTED]): Elevator Class

Taran Basati ([REDACTED]): JUnit Testing

Rozba Hakam ([REDACTED]): Floor Class 

Ilyes Outaleb ([REDACTED]): Main Class, Scheduler Class, Box Class, Floor Class 

Ali Zaid ([REDACTED]): UML Class and Sequence Diagram, ReadMe

------------------------------------------------------------------------------------------------------
Iteration 2:
Alameen Alliu ([REDACTED]): Elevator Subsystem

Taran Basati ([REDACTED]): JUnit Testing

Rozba Hakam ([REDACTED]): State Diagram, ReadMe

Ilyes Outaleb ([REDACTED]): Scheduler Subsystem, Elevator Subsystem, Sequence Diagram

Ali Zaid ([REDACTED]): UML Class and Sequence Diagram, ReadMe

------------------------------------------------------------------------------------------------------
Iteration 3: 
Alameen Alliu ([REDACTED]): UDP integration

Taran Basati ([REDACTED]): JUnit Testing

Rozba Hakam ([REDACTED]): Testing and scheduling

Ilyes Outaleb ([REDACTED]): Fixed Iteration 2, UDP integration, Modified Floor, Scheduler and Elevator to implement scheduling algorithm, made Request class and Readme.

Ali Zaid ([REDACTED]): Pushed requests from Floor to Scheduler

------------------------------------------------------------------------------------------------------------------------------------------

Iteration 4: 
Alameen Alliu ([REDACTED]): Diagrams

Taran Basati ([REDACTED]): Modified Message, Scheduler and Elevator classes to implement Faults and Timing for States, made Readme.

Ilyes Outaleb ([REDACTED]): Modified State Diagram and Modified Implementation of Transient Faults.

Rozba Hakam ([REDACTED]): Testing

Ali Zaid ([REDACTED]): Testing

------------------------------------------------------------------------------------------------------------------------------------------
Iteration 5: 
Alameen Alliu ([REDACTED]): User Interface, GUI Updater

Taran Basati ([REDACTED]): Testing and Measurements, readme.

Ilyes Outaleb ([REDACTED]): Implemented Capacity and Scalability and created ElevatorManager, provided User Interface values, readme.

Rozba Hakam ([REDACTED]): Diagrams and Final Report

Ali Zaid ([REDACTED]): User Interface and GUI Updater

------------------------------------------------------------------------------------------------------------------------------------------
Iteration Description: 
This iteration focuses on capacity where a certain threshold of passengers can embark on the elevator on any given time. Then, the user interface has 
to be created in order to visualize the execution of all previous iterations concluding this project.


------------------------------------------------------------------------------------------------------------------------------------------

Files Description:
Elevator.java: Java code that simulates the elevator and is responsible for transporting all the passengers on each floor.

ElevatorGUIUpdater.java: Java code that updates in real time the GUI with elevator values including, number of passengers, current floor, door status, faults and 
most importantly the metrics showing performance of each elevator.

ElevatorManger.java: Triggers all the elevators, allows for scalability of system and the retrieval of all elevator values.

ElevatorUserInterface.java: The user interface shows all the values made available by the Elevator Manager. It is continuously updated by the ElevatorGUIUpdater.java.

Floor.java: Simulates all the floors and is responsible for providing all the requests to the scheduler for scheduling.

Message.java: Class that is used to communicate between different ports. Serialization and deserialization is used with UDP.

Requests.txt: List of requests which are the input to the system which is read by the floor.

Scheduler.java: Manages all the elevators and provides them their respective requests to handle. Handle system faults.

UI: Base Java code to provide a basic template for the User Interface. Not used in the compilation.

------------------------------------------------------------------------------------------------------------------------------------------
Set up instructions: 
Scalabiltiy: Change the number of Elevators field in scheduler, elevatorManager and ElevatorUserInterface.

Set up Instructions Assuming IntelliG is used:
Put in a single "src" folder all java code except UI.
Then put outside the src folder but within the project folder the "Requests.txt"
Run the elevatorManager first then, the scheduler and Floor.

Alternative:
To see the output of each Elevator Individually. Go to "Current File" beside the run option -> Edit Configurations -> "+" -> "Application"
Put Name: Elevator1
"Main class" as Elevator
"Program arguments "Elevator1"
Repeat these steps for the number of elevator you wish to set for the system. See Scalability above.
Run each of these elevators in the run drop down menu.
Then run the scheduler and Floor subsystems.
You should see a seperate termianl for each elevator to easily monitor its elevator activity with ease and clarity.

------------------------------------------------------------------------------------------------------------------------------------------
Test files Instructions: 
All test files (3 total, denoted with 'Test' in file name) should have been placed in same project folder. 
Each Test class has tests for individual methods of each class. Also, assert print statements to test output.

