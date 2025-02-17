# Business Requirements
## Overview:
PetSchedule is built to help pet owners (and their cohabitants) keep a reliable log and schedule for pet care. In the scenario, Alex faces uncertainty about feeding times, walk scheduling, and food inventory.
### Objectives:
Prevent duplicate or missed pet care tasks.
Provide clear, shared scheduling information.
Alert users to low inventory levels.
Enhance communication between roommates regarding pet care.
### Use Cases
For each use case, list the functional and non-functional requirements along with links to the corresponding GitHub issues.

**Use Case 1: Register and Manage a Pet**

_Description:_

The user registers a pet with its details.
Functional Requirements:
Add/Edit/Delete/View pet profile.
(See [Non Functional Requirement ](https://github.com/bromroy/CS690-PetSchedule.App/issues/2) – Pet Registration & Management)
Non-functional Requirements:
Data security and validation.
(See [Non Functional Requirement](https://github.com/bromroy/CS690-PetSchedule.App/issues/2) – Data Security & Privacy, Issue 10 – Maintainability & Modularity)

**Use Case 2: Log a Feeding Event**

_Description:_

The user records a feeding event (time and food amount).
Functional Requirements:
Create feeding logs.
Check feeding history to avoid overfeeding.
(See [Functional Requirement](https://github.com/bromroy/CS690-PetSchedule.App/issues/1)– Feeding Log)
Non-functional Requirements:
Usability in data entry and readability.
(See [Non-Functional Requiremet](https://github.com/bromroy/CS690-PetSchedule.App/issues/2) – Usability & Accessibility)

**Use Case 3: Schedule and Log a Walk**

_Description:_

The user schedules and logs walking events.
Functional Requirements:
Create walking logs.
Schedule future walks and display upcoming tasks.
(See Issue 3 – Walking Log & Scheduling)
Non-functional Requirements:
Timely notifications and performance.
(See Issue 8 – Performance & Scalability, Issue 11 – Reliability & Error Handling)

**Use Case 4: Manage Food Inventory**

_Description:_

The user checks and updates the pet food inventory.
Functional Requirements:
Display current food levels.
Alert when inventory is low.
Update inventory on feeding/purchase.
(See [Function Requirement](https://github.com/bromroy/CS690-PetSchedule.App/issues/1) – Inventory Management)
Non-functional Requirements:
Accuracy and data integrity.
Responsive updates.
(See [Non-Functional Requiremet](https://github.com/bromroy/CS690-PetSchedule.App/issues/2) – Performance & Scalability)

**Use Case 5: Collaborative Task Tracking & Notifications**

_Description:_
Multiple users (e.g., roommates) can view and update tasks and receive notifications.
Functional Requirements:
Show shared task list.
Allow task status updates.
Send notifications/reminders.
(See [Functional Requirement](https://github.com/bromroy/CS690-PetSchedule.App/issues/1) – Reminder & Notification System, – Collaborative 