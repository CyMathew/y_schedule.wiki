# Project 2

Due date: Aug. 3, 2017
<progress min="1" max="100" value="1"></progress>
## Team
Name: Goldman and Zacks ~~Walrus Technologies~~ ~~Aero~~  
Project Name: Y Schedule  
Front End: Cyril (Angular, Servlets), Austin (Angular, Pipeline)  
Backend: Kevin (Hibernate, Pipeline), Salara (Pipeline), Zach (Testing)  
Servlets: Everyone


## Goal
Auto-generate work schedule for employees and employers based on employee time schedule preference and employer load/time balancing


### Todo
- [x] ~~Team name~~
- [x] ~~Team lead~~
- [x] ~~Project name~~
- [x] ~~User stories~~

### Requirements
* Must have more than 2 user roles.
* Must have a way for users to interact with each other
* Must use:
  * Java
  * Angular 2+
  * RDS (Oracle), EC2, Jenkins
  * Selenium
  * JUnit
  * Logging
  * Hibernate

### Project Ideas
* ~~eHarmony for housing~~
* ~~Tutoring platform (ratings, chatting)~~
* Scheduling application (labor balancing, worker schedule preferences)


### User stories

Core:
  * Allow employers (store not enterprise) to create and distribute working schedules for a given week.
  * Employee provides their availability and views their given schedules
  * The Shift Manager receives filtered schedules from the Coordinator who coordinates the schedule between the employees and the shift manager.
  * Employee reach out to coordinator in a one-on-one communication.

Stretch:
  * Region Manager can view statistics
  * Employee registers (with a provided link to generatered page)
  * Email the schedules (rather than just viewing it on the page)


User Roles:
  * Employees
  * Coordinator (Human Resources) - Communicator between employees and shift manager
  * SAM (Shift Manager) - Approves schedules
  * RAM (Region Manager) - Changes recommendations


## Pages
  Login page  
  Registration page  

## Rules
No user can create multiple companies
