This document explains how to download, build, test, and run the PetSchedule console application from our GitHub repository.
<br/>
##  1.&emsp;Prerequisites <br/>
&emsp;NET SDK 8.0 <br />
&emsp;&emsp;&emsp;verify by running:<br />
&emsp;&emsp;&emsp;dotnet --version <br />
&emsp;&emsp;&emsp;You should see output like 8.x.  If not, install from the [Microsoft .NET Download](https://dotnet.microsoft.com/en-us/download).<br>
#### A.&emsp;Git (optional but recommended) <br>
&emsp;-	If you intend to clone the repository via the command line, ensure Git is installed:<br/>
&emsp;&emsp;&emsp;git --version &emsp;&emsp; <br>
&emsp;&emsp;&emsp;o If not installed, visit [Git Downloads](https://git-scm.com/downloads) or use your preferred Git client. <br/>
#### B.&emsp;Spectre.Console <br/>
&emsp;&emsp;&emsp; - Already included via NuGet references. When you run dotnet restore, it will be installed automatically. <br/>
#### C.&emsp;xUnit & Coverlet (for testing/coverage) <br/>
&emsp;&emsp;&emsp;- Also included via NuGet references. No extra steps needed beyond dotnet restore. <br/>
<br/>
## 2.&emsp; Download the Repository <br/>
&emsp;Option A: Using Git (recommended) <br/>
&emsp;&emsp;1.&emsp;Open a terminal (Command Prompt, PowerShell, or Bash).<br/>
&emsp;&emsp;2.&emsp;Navigate to the directory where you want to clone the repo. <br/>
&emsp;&emsp;3.&emsp;Run: <br/>

&emsp;&emsp;git clone https://github.com/<your-org-or-username>/PetSchedule.git
(Replace <your-org-or-username> with the actual GitHub path.)<br/>
&emsp;&emsp;4.&emsp;Navigate into the folder: <br/>
&emsp;&emsp;cd PetSchedule<br/>
<br/>
&emsp;&emsp;Option B: Download Zip <br/>
&emsp;&emsp;&emsp;1.	Visit the GitHub repository in your browser.<br/>
&emsp;&emsp;&emsp;2.	Click the green “Code” button, then choose “Download ZIP.”<br/>
&emsp;&emsp;&emsp;3.	Extract the ZIP file to your preferred directory.<br/>
&emsp;&emsp;&emsp;4.	Open that folder in a terminal or your IDE (VS Code, Visual Studio, Rider, etc.).<br/>
## 3.&emsp;Build the Solution <br/>
&emsp;&emsp;1.&emsp;Open a terminal in the root folder (where PetSchedule.sln is located). <br/>
&emsp;&emsp;2.&emsp;Restore NuGet packages (this also happens automatically when you build, but you can do it explicitly):<br/>
&emsp;&emsp;&emsp;dotnet restore<br/>
&emsp;&emsp;3.&emsp;the entire solution:<br/>
&emsp;&emsp;&emsp;&emsp;dotnet build<br/>
&emsp;&emsp;4.&emsp;You should see a message like: <br/>
&emsp;&emsp;&emsp;&emsp;Build succeeded.<br/>
&emsp;&emsp;&emsp;&emsp;0 Warning(s)<br/>
&emsp;&emsp;&emsp;&emsp;0 Error(s)<br/>

## 4.&emsp;Run the Tests (Optional But Recommended)
&emsp;&emsp;We have a test project named PetSchedule.Tests that checks the main features of the application.<br/>
&emsp;&emsp;&emsp;dotnet test, this runs all xUnit tests.<br/>
&emsp;&emsp;&emsp;If you’re enforcing coverage thresholds, you can also do:<br/>
&emsp;&emsp;&emsp;dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=console /p:Threshold=80 /p:ThresholdType=line<br/>
&emsp;&emsp;&emsp;(Modify or remove coverage settings if you don’t need them.)<br/>
&emsp;&emsp;&emsp;If all tests pass, you’ll see an output indicating Passed for each test suite.<br/>
 
## 5.&emsp;Run the Console Application<br/>
&emsp;&emsp;With everything built, you can run the console app:<br/>
&emsp;&emsp;run --project PetSchedule.App<br/>
&emsp;&emsp;Sample output might look like: <br>

Welcome to the PetSchedule Console App!
---------------------------------------
1) List all pets
2) Add a new pet
3) Feed a pet
4) Walk a pet
5) Check upcoming scheduled events
6) Schedule a new event
7) Manage food inventory
0) Exit<br/>
Choose an option:<br/>
Use the menu to explore the features:<br/>
•	List all pets: Displays currently registered pets.<br/>
•	Add a new pet: Prompts you for a pet name and registers it in the system (in-memory).<br/>
•	Feed a pet: Prompts for a Pet ID and amount of food. Checks inventory before feeding.<br/>
•	Walk a pet: Prompts for Pet ID and walk duration.<br/>
•	Check upcoming scheduled events: Checks any scheduled feed or walk events due within a chosen timeframe.<br/>
•	Schedule a new event: Let’s you pick which Pet and schedule either a feed or walk for a future time.<br/>
•	Manage food inventory: Displays current food stock, with an option to add more.<br/>
Press 0 to exit.


