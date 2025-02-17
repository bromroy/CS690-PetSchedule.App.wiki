# Project scenario:


   

A Day in the Life of Alex

### Morning

Alex is running late for work again. Before rushing out the door, they glance at their dog, Max, wagging his tail by the leash. “I’ll take you for a walk tonight, buddy,” Alex promises.

Alex quickly fills Max’s food bowl but wonders if they’re feeding him too much. “I think this is the right amount,” they mutter, but they’re not sure when Max last ate.

 

### Late Morning

At work, Alex gets a text from their roommate: “Did you walk Max this morning, or should I take him out now?” Alex pauses, trying to remember. “Go ahead and take him now,” they reply, realizing there’s no way to check who walked Max last.

 

### Lunch

During lunch, Alex scrolls through a pet care forum. A post catches their eye: “How often should I feed my dog? Tips for walking schedules.” Alex thinks about how Max sometimes seems overfed and how walks have become inconsistent.

They consider creating a schedule but feel overwhelmed at the thought of managing it.

 

### Afternoon

On the way home, Alex stops by the pet store to grab more dog food. Standing in the aisle, they can’t remember how much food is left in the bag at home. They buy a new one anyway, just to be safe.

 

### Evening

Back home, Alex finds their roommate in the living room, playing with Max. “Did you feed him already?” Alex asks. Their roommate nods, and Alex realizes they fed him this morning too. “We really need to keep track of this,” Alex says, looking at Max happily wagging his tail.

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

# Constraints:

.NET Version: The project must use .NET 8 as the runtime environment.
User Interface: The application must provide a console-based UI for user interaction.

## Prototype:
![](https://github.com/bromroy/CS690-PetSchedule.App/blob/main/PetScheduleWireFrame.png)

