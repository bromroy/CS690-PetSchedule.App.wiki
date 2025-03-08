<!DOCTYPE html>
<html>

<body>


<p>This page explains how to <strong>run</strong> the PetSchedule console application, <strong>navigate</strong> its menu, and <strong>perform core tasks</strong> like registering pets, feeding, walking, and scheduling events.</p>

<h2>1. Introduction</h2>
<p><strong>PetSchedule</strong> is a console-based tool to help you manage:</p>
<ul>
  <li>Registered pets</li>
  <li>Food inventory</li>
  <li>Scheduled feed/walk events</li>
  <li>Notifications for upcoming tasks</li>
</ul>

<h2>2. Getting Started</h2>
<ol>
  <li>Ensure you have the necessary .NET runtime or a self-contained PetSchedule build.</li>
  <li>Open a terminal/command prompt in the PetSchedule root folder.</li>
  <li>Run:
    <pre><code>dotnet run --project PetSchedule.App
</code></pre>
  </li>
</ol>
<p>A menu will appear.</p>

<h2>3. Main Menu Overview</h2>
<pre><code>Welcome to PetSchedule!
-----------------------
1) List all pets
2) Add a new pet
3) Feed a pet
4) Walk a pet
5) Check upcoming scheduled events
6) Schedule a new event
7) Manage food inventory
0) Exit
</code></pre>
<p>Enter the number of your choice and press <code>Enter</code>.</p>

<h2>4. Menu Options in Detail</h2>

<h3>4.1. List All Pets</h3>
<p>Shows each pet’s ID, Name, FeedRecords, and WalkRecords count.</p>
<ol>
  <li>Choose <strong>1</strong> in the main menu.</li>
  <li>See output listing all current pets.</li>
</ol>

<h3>4.2. Add a New Pet</h3>
<p>Registers a new pet in the system.</p>
<ol>
  <li>Choose <strong>2</strong>, press Enter.</li>
  <li>Enter a pet name (e.g., “Daisy”).</li>
  <li>Pet added with a unique ID.</li>
</ol>

<h3>4.3. Feed a Pet</h3>
<p>Logs a feeding event and deducts from inventory.</p>
<ol>
  <li>Choose <strong>3</strong>.</li>
  <li>Enter Pet ID.</li>
  <li>Enter food amount.</li>
  <li>If enough stock, a feed record is created. Otherwise, you’re prompted to add more food.</li>
</ol>

<h3>4.4. Walk a Pet</h3>
<p>Logs a walk event with start/end times.</p>
<ol>
  <li>Choose <strong>4</strong>.</li>
  <li>Enter Pet ID and duration in minutes.</li>
  <li>System records the walk from “now” to “now + duration.”</li>
</ol>

<h3>4.5. Check Upcoming Scheduled Events</h3>
<p>Shows feed/walk events that will occur within a user-specified timeframe.</p>
<ol>
  <li>Choose <strong>5</strong>.</li>
  <li>Enter how many minutes ahead to check.</li>
  <li>All events within that window are displayed and marked as notified.</li>
</ol>

<h3>4.6. Schedule a New Event</h3>
<p>Schedules a future feed or walk for a given pet.</p>
<ol>
  <li>Choose <strong>6</strong>.</li>
  <li>Enter Pet ID, event type, and minutes from now.</li>
  <li>Event is stored; you can see it when you check upcoming events.</li>
</ol>

<h3>4.7. Manage Food Inventory</h3>
<p>Add to or review current food stock.</p>
<ol>
  <li>Choose <strong>7</strong>.</li>
  <li>View current stock. Optionally add more units.</li>
</ol>

<h3>4.8. Exit</h3>
<p>Select <strong>0</strong> to close the application.</p>

<h2>5. Troubleshooting &amp; Tips</h2>
<ul>
  <li><strong>Invalid Pet ID:</strong> If a pet doesn’t exist, you’ll see an error. Use “List all pets” to confirm IDs.</li>
  <li><strong>Insufficient Inventory:</strong> If you run out of food, go to “Manage food inventory” to add more.</li>
  <li><strong>Data Persistence:</strong> v1 uses in-memory storage; data resets on exit.</li>
</ul>



</body>
</html>
