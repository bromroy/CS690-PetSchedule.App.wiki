<!DOCTYPE html>
<html>

<body>
<p>This page explains how to <strong>download</strong>, <strong>build</strong>, <strong>test</strong>, and <strong>run</strong> the PetSchedule console application from our GitHub repository.</p>

<h2>1. Prerequisites</h2>
<ol>
  <li>
    <strong>.NET SDK 8.0 or Higher</strong><br>
    Verify by running:
    <pre><code>dotnet --version</code></pre>
    You should see output like <code>8.x</code> If not, install from 
    <a href="https://dotnet.microsoft.com/en-us/download" target="_blank">Microsoft .NET Download</a>.
  </li>
  <li>
    <strong>Git (optional but recommended)</strong><br>
    If you intend to clone the repository via command line:
    <pre><code>git --version</code></pre>
    If not installed, visit <a href="https://git-scm.com/downloads" target="_blank">Git Downloads</a> or use a preferred Git client.
  </li>
</ol>

<h2>2. Download the Repository</h2>
<p>You have two main options for downloading:</p>

<h3>Option A: Using Git</h3>
<ol>
  <li>Open a terminal and navigate to where you want the repo.</li>
  <li>Run:
    <pre><code>git clone https://github.com/bromroy/CS690-PetSchedule.App/PetSchedule.git
cd PetSchedule
</code></pre>
   
  </li>
</ol>

<h3>Option B: Download Zip</h3>
<ol>
  <li>Go to the GitHub repository in your browser.</li>
  <li>Click the green “Code” button, then choose “Download ZIP.”</li>
  <li>Extract the ZIP file to your desired folder.</li>
</ol>

<h2>3. Build the Solution</h2>
<ol>
  <li>Open a terminal in the root folder where <code>PetSchedule.sln</code> is.</li>
  <li>Restore NuGet packages (optional):
    <pre><code>dotnet restore</code></pre>
  </li>
  <li>Build the entire solution:
    <pre><code>dotnet build</code></pre>
  </li>
  <li>Look for “Build succeeded” in the output.</li>
</ol>

<h2>4. Run the Tests (Optional)</h2>
<pre><code>dotnet test
</code></pre>
<p>For code coverage (e.g., 80%), you can do:</p>
<pre><code>dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=console /p:Threshold=80 /p:ThresholdType=line
</code></pre>

<h2>5. Run the Console Application</h2>
<pre><code>dotnet run --project PetSchedule.App
</code></pre>
<p>This command launches the console menu. You can then explore “List pets,” “Add pets,” etc.</p>

<h2>6. Debugging in VS Code (Optional)</h2>
<ol>
  <li>Open the <code>PetSchedule</code> folder in VS Code.</li>
  <li>Create or edit your <code>.vscode/launch.json</code> to reference 
      <code>PetSchedule.App/bin/Debug/net8.0/PetSchedule.App.dll</code>.
  </li>
  <li>Press F5 or “Start Debugging.”</li>
</ol>

<h2>7. Common Issues</h2>
<ul>
  <li><strong>Missing .NET SDK</strong>: Install .NET 8 or higher.</li>
  <li><strong>Permission Errors</strong>: On Unix-like systems, ensure proper executable permissions.</li>
</ul>


</body>
</html>
