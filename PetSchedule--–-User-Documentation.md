## 1. Introduction
PetSchedule is a console-based application designed to help users track and manage:<br/><br/>
•	Pets (registration, feeding, walking records)<br>
•	Food inventory (how much food is in stock)<br>
•	Scheduled events (future feedings or walks)<br>
•	Notifications (what events are coming up soon)<br/><br/>
This user guide explains how to run the console application, navigate its menu, and perform common tasks like feeding or walking a pet. <br/>
 
## 2.&emsp;Getting Started
&emsp;1.&emsp;<b>Prerequisites</b><br/>
&emsp;&emsp;o&emsp;A Windows, Mac, or Linux machine with the .NET Runtime installed.<br/>
&emsp;2.&emsp;<b>Launch the App</b><br/>
&emsp;&emsp;o&emsp;Double-click on the compiled .exe (if provided) in Windows or<br/>
&emsp;&emsp;o&emsp;Open a terminal and run:<br/>
&emsp;&emsp;&emsp;&emsp;dotnet run --project PetSchedule.App<br/>
&emsp;&emsp;o&emsp;The console window will appear with the PetSchedule main menu. <br/>
## 3.&emsp;Main Menu Overview <br/>
&emsp;When you start PetSchedule, you’ll see a menu similar to:<br/>

&emsp;Welcome to the PetSchedule Console App! <br/>
&emsp;---------------------------------------<br/>
&emsp;1) List all pets<br/>
&emsp;2) Add a new pet<br/>
&emsp;3) Feed a pet<br/>
&emsp;4) Walk a pet<br/>
&emsp;5) Check upcoming scheduled events<br/>
&emsp;6) Schedule a new event <br/>
&emsp;7) Manage food inventory <br/>
&emsp;0) Exit <br/>
&emsp;Choose an option:<br/>
&emsp;&emsp;•&emsp;Use your keyboard to enter the number of the operation you want, then press Enter.<br/>
&emsp;&emsp;•&emsp;After completing a task, you’ll return to the main menu, or you’ll be prompted to press a key to continue.<br/>
&emsp;Below is a breakdown of each menu option.<br/>
 
## 4.&emsp;Menu Options in Detail<br/>
##### <b>4.1. List All Pets</b><br/>
&emsp;&emsp;&emsp;<b>What it does:</b> Shows a list of every pet currently registered in the system,<br/>
&emsp;&emsp;&emsp;including each pet’s ID, Name, and how many FeedRecords and WalkRecords they have.<br/><br/>
&emsp;&emsp;&emsp;How to use:<br/>
&emsp;&emsp;&emsp;&emsp;1.&emsp;Type 1 at the main menu.<br/>
&emsp;&emsp;&emsp;&emsp;2.&emsp;Press <b>Enter </b>.<br/>
&emsp;&emsp;&emsp;&emsp;3.&emsp;The console lists the pets in a table or simple text format.<br/>
<b>Example Output:</b><br/>

--- LIST ALL PETS ---<br/>
ID: 1, Name: Max, FeedRecords: 2, WalkRecords: 1 <br/>
ID: 2, Name: Bella, FeedRecords: 0, WalkRecords: 2 <br/>
##### <b> Add a New Pet </b> <br/>
&emsp;&emsp;•&emsp;What it does: Lets you register a new pet by giving it a name. The system assigns an ID automatically. <br/>
&emsp;&emsp;•&emsp;How to use: <br/>
&emsp;&emsp;&emsp;1.&emsp;Type 2 at the main menu and press Enter.<br/>
&emsp;&emsp;&emsp;2.&emsp;You’ll be prompted for a Pet Name. Type the name (e.g., “Charlie”) and press Enter. <br/>
&emsp;&emsp;&emsp;3.&emsp;The system displays Pet added successfully with the newly assigned ID.<br/>
Example:<br/>

#### --- ADD A NEW PET ---<br/>
Enter pet name: Daisy<br/>
Pet 'Daisy' added with ID 3. <br/>
Press any key to return to the menu... <br/>
4.3. Feed a Pet<br/>
&emsp;&emsp;What it does: Records a feeding event for a specific pet, capturing the amount of food given. <br/>
&emsp;&emsp;Also reduces the corresponding amount of food from inventory.<br/>
&emsp;&emsp;Important: You must have enough food in stock before feeding. Otherwise, the system will alert you to add more.<br/>
&emsp;&emsp;•&emsp;How to use:<br/>
&emsp;&emsp;1.&emsp;Type 3 at the main menu and press Enter.<br/>
&emsp;&emsp;2.&emsp;Enter the Pet ID (must exist).<br/>
&emsp;&emsp;3.&emsp;Enter the amount of food (e.g., “1.5” cups).<br/>
&emsp;&emsp;4.&emsp;If there’s enough inventory, a feed record is created, and the system confirms Pet ID # fed at [time].<br/>
&emsp; If not enough food is available, you’re prompted to add more via “Manage food inventory.”<br/>
Example:<br/>

--- FEED A PET ---<br/>
Enter Pet ID to feed: 1<br/>
Enter amount of food (cups): 2<br/>
Pet ID 1 was fed 2 cups at 2025-02-17 09:42:15 UTC. <br/>
Press any key to return to the menu... <br/>
4.4. Walk a Pet<br/>
•	What it does: Records a walk event for a specific pet, logging start and end times.<br/>
•	How to use:<br/>
1.	Type 4 at the main menu.<br/>
2.	Enter the Pet ID.<br/>
3.	Enter duration in minutes (e.g., “30”). <br/>
4.	The system calculates the start (current time) and end (start + duration), then logs the walk.<br/>
Example:

--- WALK A PET --- <br/>
Enter Pet ID to walk: 2 <br/>
How many minutes for the walk? 20 <br/>
Pet ID 2 walked from 2025-02-17 10:00:00 UTC to 2025-02-17 10:20:00 UTC (Record ID: 1).<br/>
Press any key to return to the menu... <br/>
4.5. Check Upcoming Scheduled Events <br/>
•	What it does: Displays future events (feeding or walking) that are due within a user-specified time frame.<br/>
 Once displayed, it marks those events as notified, so they don’t keep reappearing.<br/>
•	How to use: <br/>
1.	Type 5 at the main menu. <br/>
2.	You’ll be prompted: “Check events within how many minutes?” <br/>
3.	Enter a number (e.g., “10”).<br/>
4.	The system shows any events scheduled between now and now + 10 minutes.<br/>
5.	Each event is marked as IsNotified = true, so they won’t appear again. <br/>
Example: <br/>

--- CHECK UPCOMING EVENTS --- <br/>
Check within how many minutes? 10 <br/>
Events due soon: <br/>
- Pet #1 -> Feed at 2025-02-17 10:15:00 UTC (Event ID: 2) <br/>
Marked as notified. <br/>
Press any key to return to the menu... <br/>
4.6. Schedule a New Event<br/>
•	What it does: Allows you to schedule a future feed or walk event for a pet. <br/>
•	How to use:<br/>
1.	Type 6 at the main menu. <br/>
2.	Enter the Pet ID. <br/>
3.	Choose Event Type (1 for Feed, 2 for Walk). <br/>
4.	Enter how many minutes from now the event should occur. <br/>
5.	The system creates a ScheduledEvent for that time.<br/>
Example: <br/>

--- SCHEDULE A NEW EVENT --- <br/>
Enter Pet ID: 2 <br/>
Event type (1=Feed, 2=Walk): 1 <br/>
How many minutes from now to schedule? 15 <br/>
Scheduled Feed event for Pet 2 at 2025-02-17 10:30:00 UTC. <br/>
Press any key to return to the menu...<br/>
4.7. Manage Food Inventory <br/>
•	What it does: Shows how much food is currently in stock and lets you add more food if needed. <br/>
•	How to use: <br/>
1.	Type 7 at the main menu. <br/>
2.	The system displays the current stock (e.g., “4.0 cups”). <br/>
3.	You can choose to add more stock by entering the amount (e.g., “10”), which updates the total. <br/>
Example: <br/>

--- MANAGE FOOD INVENTORY --- <br/>
Current food stock: 2.5 cups <br/>
1) Add new food stock <br/>
0) Return to main menu <br/>
Choice: 1<br/>
Enter amount of food to add: 5 <br/>
Food stock updated. Current stock = 7.5 cups. <br/>
Press any key to return to the menu... <br/>
4.8. Exit <br/>
•	What it does: Closes the console application. <br/>
•	How to use: <br/>
1.	Enter 0 at the main menu. <br/>
2.	The system displays a farewell message and exits. <br/>
 
5. Troubleshooting & Tips <br/>
1.	Incorrect Pet ID: If you try to feed or walk a non-existent Pet ID, you’ll see an error like: <br/>

No pet found with ID 999 <br/>
Double-check you have the correct ID (use “List all pets” first). <br/>
2.	Not Enough Inventory: When feeding a pet, if you do not have enough stock: <br/>

Not enough food in inventory! Please add more stock first. <br/>
Go to “Manage food inventory” and add enough units. <br/>
3.	No Upcoming Events: If you schedule an event far in the future and check for events within a smaller timeframe, you might see: <br/>
No scheduled events within that timeframe. <br/>
This is normal. Increase the timeframe or wait until closer to the event time. <br/>
4.	Console Clutter: The application may clear the screen at various points. <br/> 
You can scroll up in your terminal to see previous output if needed. <br/>