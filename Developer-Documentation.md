<!DOCTYPE html>
<html>
<body>

<p>
  This page is intended for <strong>developers</strong> who wish to contribute, add new features, 
  or modify the <em>PetSchedule</em> application. We’ll cover the solution structure, 
  coding standards, testing approach, and recommended steps for feature development.
</p>

<hr>

<h2>1. Overview of the Codebase</h2>
<p>
  The PetSchedule solution uses a <strong>layered architecture</strong> to separate 
  UI/Presentation (<em>PetSchedule.App</em>), domain logic (<em>PetSchedule.Core</em>), 
  and infrastructure (<em>PetSchedule.Infrastructure</em>). 
  The following projects exist in the repository:
</p>
<ol>
  <li>
    <strong>PetSchedule.App</strong> (Console UI)
    <ul>
      <li>Contains <code>Program.cs</code> and Spectre.Console menu logic</li>
      <li>Minimal business logic; calls into <em>Core</em> interfaces to perform actions</li>
    </ul>
  </li>
  <li>
    <strong>PetSchedule.Core</strong> (Domain/Business Layer)
    <ul>
      <li>Contains domain <strong>entities</strong> (e.g., Pet, FeedRecord, WalkRecord)</li>
      <li>Defines domain <strong>interfaces</strong> (<code>IPetService</code>, <code>INotificationService</code>, etc.)</li>
      <li>Holds business rules and domain logic <em>(if not delegated to Infrastructure)</em></li>
    </ul>
  </li>
  <li>
    <strong>PetSchedule.Infrastructure</strong> (Data Access / Implementation)
    <ul>
      <li>Implements Core interfaces with <em>in-memory</em> logic or database access</li>
      <li>For example, <code>InMemoryPetService</code>, <code>InMemoryNotificationService</code></li>
      <li>Replaceable if/when we want EF Core or another data store</li>
    </ul>
  </li>
  <li>
    <strong>PetSchedule.Tests</strong> (xUnit Test Project)
    <ul>
      <li>Covers unit tests for services in <em>Core</em> and <em>Infrastructure</em></li>
      <li>Uses <strong>Coverlet</strong> for coverage verification</li>
    </ul>
  </li>
</ol>

<hr>

<h2>2. Getting the Code</h2>
<ol>
  <li>
    <strong>Clone the Repository</strong>: 
    <pre><code>git clone https://github.com/bromroy/CS690-PetSchedule.App.git
cd PetSchedule
</code></pre>
  </li>
  <li>
    <strong>Restore &amp; Build</strong>:
    <pre><code>dotnet restore
dotnet build
</code></pre>
  </li>
  <li>
    <strong>Run Tests</strong> (optional):
    <pre><code>dotnet test
</code></pre>
  </li>
</ol>

<hr>

<h2>3. Adding New Features</h2>
<p>
  This section outlines the recommended workflow for developing and adding features:
</p>

<h3>3.1. Identify Where Your Change Belongs</h3>
<ul>
  <li>
    <strong>PetSchedule.Core</strong>: 
    <em>Domain logic</em>, new or modified entities, domain interfaces, or rules.
  </li>
  <li>
    <strong>PetSchedule.Infrastructure</strong>: 
    <em>Implementation</em> details for Core interfaces. If your feature involves data persistence (e.g., storing new records), 
    this is where you’d add a repository or service class.
  </li>
  <li>
    <strong>PetSchedule.App</strong>: 
    Console UI code, user interaction (menu prompts, Spectre.Console styling). 
    Generally minimal logic here—just call into Core/Infrastructure for actual operations.
  </li>
</ul>

<h3>3.2. Steps to Add a Feature</h3>
<ol>
  <li>
    <strong>Define the Requirement or User Story</strong>: 
    For example, “We want to track <code>VetAppointments</code> for each pet.”
  </li>
  <li>
    <strong>Update/Extend the Domain</strong> (if needed):
    <ul>
      <li>Add a new entity <code>VetAppointment</code> to <em>PetSchedule.Core/Entities</em></li>
      <li>Add an interface method to <code>IPetService</code> or a new interface if necessary</li>
      <li>Ensure the domain model remains consistent and well-defined</li>
    </ul>
  </li>
  <li>
    <strong>Implement in Infrastructure</strong>:
    <ul>
      <li>Create or update a service (e.g., <code>InMemoryPetService</code>) to handle new domain operations</li>
      <li>Store data in in-memory lists or a real database, depending on the approach</li>
    </ul>
  </li>
  <li>
    <strong>Expose in Console UI</strong>:
    <ul>
      <li>Add a new menu option or integrate into an existing option in <code>Program.cs</code></li>
      <li>Use Spectre.Console prompts or selection menus to gather input</li>
      <li>Call the new/updated service method(s) and show results to the user</li>
    </ul>
  </li>
  <li>
    <strong>Write/Update Tests</strong>:
    <ul>
      <li>Add or extend xUnit tests in <em>PetSchedule.Tests</em> to cover the new feature</li>
      <li>Check coverage: <code>dotnet test /p:CollectCoverage=true ...</code></li>
      <li>Aim for above 80% coverage</li>
    </ul>
  </li>
  <li>
    <strong>Document</strong>:
    <ul>
      <li>Update or create relevant wiki pages (e.g., new Activity Diagram if needed)</li>
      <li>Add usage instructions in the <em>User Documentation</em> if it’s a user-facing feature</li>
    </ul>
  </li>
</ol>

<hr>

<h2>4. Coding Standards &amp; Best Practices</h2>
<p>Below are some guidelines to keep the codebase clean and maintainable:</p>
<ul>
  <li><strong>Follow .NET Naming Conventions</strong>: Classes in PascalCase, methods in PascalCase, local variables in camelCase, etc.</li>
  <li><strong>Keep Domain Logic in Core</strong>: The <em>App</em> project should only handle UI or console interaction, not business rules.</li>
  <li><strong>Minimize Console.WriteLine() in Infrastructure/Core</strong>: Instead, surface messages through return values or exceptions, and let <em>App</em> handle user output.</li>
  <li><strong>Ensure Each Feature Has Tests</strong>: For new interfaces, add relevant test classes in <em>PetSchedule.Tests</em>. Use <code>Fact</code> or <code>Theory</code> from xUnit.</li>
</ul>

<hr>

<h2>5. Testing &amp; Coverage</h2>
<ol>
  <li>Use <strong>xUnit</strong>:
    <pre><code>dotnet test
</code></pre>
  </li>
  <li>Check Coverage with <strong>Coverlet</strong> (optional, but recommended):
    <pre><code>dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=console /p:Threshold=80 /p:ThresholdType=line
</code></pre>
    <p>If coverage is below 80%, identify uncovered lines (Coverlet output) and add more tests.</p>
  </li>
</ol>

<hr>

<h2>6. Pull Requests &amp; Merging</h2>
<p>
  We recommend using a <strong>feature-branch workflow</strong>:
</p>
<ol>
  <li><strong>Create a Branch</strong>: <code>git checkout -b feature/my-new-feature</code></li>
  <li><strong>Commit &amp; Push</strong> changes to the branch</li>
  <li><strong>Open a Pull Request</strong> on GitHub to merge into <code>main</code> or <code>dev</code></li>
  <li><strong>Review</strong>: Team members review code, request changes if needed</li>
  <li><strong>Merge</strong> once approved</li>
</ol>

<p>
  Before merging, ensure:
</p>
<ul>
  <li>All <strong>tests pass</strong></li>
  <li>You have <strong>adequate coverage</strong> for new features</li>
  <li>Documentation is updated if it’s a user-facing or domain-changing feature</li>
</ul>

<hr>

<h2>7. Roadmap for Future Enhancements</h2>
<p>If you plan to extend PetSchedule with more advanced scenarios (e.g., <em>real database, multi-user login, notifications via email</em>), you can do so by:</p>
<ul>
  <li><strong>Replacing InMemory Repositories</strong> with EF Core (SQL, PostgreSQL, etc.)</li>
  <li><strong>Adding a Web or Mobile UI</strong> while still calling <em>Core</em> for business logic</li>
  <li><strong>Integrating Third-Party Services</strong> (e.g., Twilio for SMS reminders)</li>
</ul>

<hr>

<h2>8. Additional Resources</h2>
<ul>
  <li><strong>User Documentation</strong>: For end-user instructions on console usage</li>
  <li><strong>Domain Model / Activity Diagrams</strong>: For understanding the entity relationships and use case flows</li>
  <li><strong>Deployment Guide</strong>: If you need to publish or distribute the app</li>
  <li><strong>Spectre.Console Documentation</strong>: <a href="https://spectreconsole.net/" target="_blank">https://spectreconsole.net/</a></li>
</ul>

<hr>

<h2>9. Conclusion</h2>
<p>
  By following these guidelines, you can easily contribute to PetSchedule’s codebase, 
  maintain a clean architecture, and add value without breaking existing features. 
  If you have questions or suggestions, 
  please open an Issue or Pull Request in the GitHub repository!
</p>

</body>
</html>
