Theoretical Part:
Extreme Programming (XP) is an agile development methodology aimed at achieving speed and simplicity by following strict rules and guiding values. XP relies on short development cycles, continuous testing, and close collaboration. XP focuses on user feedback and short release cycles to make the process flexible and adapt it in real-time to client needs.

A Little History:
Creator: Kent Beck, one of the leading software development experts, known for his contributions to software development methods.

Created: XP (Extreme Programming) was developed in the 1990s in response to the need to improve the speed and quality of software development processes. The initial inspiration came from Beck's experiences working on projects where the focus was on tight collaboration and rapid changes.

Agile Software Development Method: XP is one of the most popular Agile methods. Its main goal is to make software development flexible, high-quality, and well-adapted to the changing needs of clients. XP focuses on small iterations, continuous code development, and close teamwork.

Difficulties in Implementation
Requires High Discipline: XP demands strict adherence to practices such as pair programming, continuous integration, and frequent releases. Not all teams are ready for such a level of discipline.

Intensive Communication: XP requires close collaboration both within the team and with the client. This can be difficult in remote teams or when communication with the client is limited.

Focus on Development
XP focuses primarily on technical development: high-quality code, refactoring, testing, and iterations. Less attention is paid to project management or the needs of larger organizations, which is why Scrum or Kanban are often preferred.

For leaders seeking a clear structure and control, Scrum, with its framework (sprints, roles, artifacts), seems more attractive.

Not Suitable for Large Projects
XP works best in small teams (3–10 people) because it requires close communication. In larger teams or more complex organizational structures, implementing XP can be very difficult.

In large projects with many stakeholders, Scrum or SAFe (Scaled Agile Framework) offer a more structured approach.

Difficulties in Understanding the Practices
Many XP practices, such as pair programming, create skepticism in teams and organizations:

Pair programming may seem inefficient because one task requires two people to participate.

Continuous code refactoring and writing unit tests may seem unnecessary if the importance of code quality is not understood in the company.

Limited Adaptability to Hybrid Methods
Nowadays, hybrid methods (e.g., Scrum + Kanban) are often used. XP is less flexible in this regard and difficult to combine with other approaches.

Scrum offers a clearer and more structured process with its roles and artifacts.

When is XP Relevant:
In small team projects, where there are high technical requirements.

Projects where code quality is critically important.

Projects where requirements change frequently and rapid adaptation is needed.

XP Core Values
Simplicity: Always look for the simplest and most effective solution that meets the needs. Simplicity helps avoid unnecessary complexity and focus on essential features.

Communication: XP emphasizes fast and open communication so team members can discuss issues and find solutions together. Problems are solved faster when the whole team is involved and reacts promptly.

Feedback: Developers are in continuous contact with clients and receive feedback on every new version. XP implements frequent releases to ensure continuous development and improvements.

Courage: The team needs the courage to be open about progress and possible problems. If a task does not go as planned, the team takes responsibility and adjusts its approach.

Respect: Respect between team members and clients is essential for the team to work together and share responsibility. XP values each member's contribution and builds trust.

XP Core Principles
Rapid Feedback: Team members understand the received feedback and respond to it immediately.

Assumed Simplicity: Developers focus on the task at hand and follow the principles of YAGNI (You Ain't Gonna Need It) and DRY (Don't Repeat Yourself).

Incremental Changes: Small incremental changes to the product work better than large changes made at once.

Embracing Change: If the client feels that the product needs changes, developers support this decision and plan how to implement the new requirements.

Quality Work: A well-working team creates a valuable product and is proud of it.

5 XP Phases and Iterative Development Cycle
1. Planning
The client meets with the development team and shares requirements in the form of user stories, which describe the desired outcomes and help understand the necessary functionalities.

Estimation: The development team estimates user stories and creates a release plan for smaller iterations, each covering a necessary functional part.

Spikes – when a user story is difficult to estimate, short research periods can be used to gather the necessary information.

2. Design
Simplicity: XP emphasizes that the design must be clear and structured. This helps avoid complexity, duplication, and focus on the most important things.

A well-thought-out design adds logic and structure to the project.

3. Coding
Coding Standards – All team members follow a unified coding style.

Pair Programming – Two developers work together at one computer, switching roles between writing code and reviewing it.

Continuous Integration – Code is integrated regularly to detect errors early.

Collective Ownership – All team members are responsible for all code.

4. Testing
Test-Driven Development (TDD): Each function is written with unit tests to ensure it works as expected.

Acceptance Tests: Client-run tests to check if the system meets business requirements.

5. Listening
Continuous communication – Clients and project managers participate to ensure the team understands the client’s needs and adapts the system according to changes and demands.

12 XP Practices
Planning Game: Used to set goals and define objectives.

Client Tests: Tests created by the client to ensure the new feature meets the requirements.

Small Releases: Regular releases to receive continuous feedback.

Simple Design: Only necessary functionality is added to the design.

Pair Programming: Two developers work together at the same time on one computer to ensure quality.

Test-Driven Development (TDD): Coding is directed by tests to ensure high quality.

Refactoring: Continuous improvement of code structure and removal of unnecessary parts.

Collective Ownership: All developers are responsible for all code.

Continuous Integration: Code is integrated multiple times a day.

Sustainable Pace: Workload is defined to avoid overload.

Metaphor: A shared understanding of the team's operational principles.

Coding Standard: A unified coding style that makes code understandable to everyone.

Theoretical Task 5: Grouping 12 XP Practices
Task:

XP contains 12 practices. Group them into three categories:

Collaboration and Teamwork Practices

Code and Development Quality Practices

Project Management or Planning Practices

Code Refactoring
XP teams use refactoring to deliver well-designed and business-valuable software in each short iteration. The goal of this technique is continuous improvement of the code by removing excess parts, unnecessary functions, and increasing the cohesion of the code while decentralizing elements. An XP team member would recommend keeping the code clean and simple so it is easy to understand and modify when needed.

Theoretical Appendix: ERD (Entity-Relationship Diagram) in the XP Context
Why ERD fits XP?

Extreme Programming (XP) focuses on rapid development and close collaboration. In order for the whole team (including clients!) to understand the system's data model early in development, visual representation of data structures is very important. ERD diagrams help achieve this.

What is an ERD (Entity-Relationship Diagram)?
ERD, or Entity-Relationship Diagram, is a visual representation showing how data entities are related.

ERD depicts:
Entities – for example, "User", "Order", "Product"

Attributes – for example, "user_name", "email", "price"

Relationships – for example, "user makes orders", "product belongs to a category"

XP and ERD Intersections:

<html>
<body>
<!--StartFragment--><html><head></head><body>
XP Practice | How ERD Helps
-- | --
Planning Game | ERD helps quickly model data structures derived from user stories.
Simple Design | ERD helps avoid unnecessary complexity – only the necessary entities and relationships!
Client Tests | ERD allows the client to confirm that data meets their expectations.
Refactoring | A visual data model helps better understand what to change and how.
Collective Ownership | All team members can understand the ERD – easy overview of data.

</body></html><!--EndFragment-->
</body>
</html>

ERD Basic Components

<html>
<body>
<!--StartFragment--><html><head></head><body>
Symbol/Element | Explanation
-- | --
Entity | Data object (e.g., User, Order)
Attribute | Descriptive property (e.g., name, created_at)
Relationship | Link between two entities (e.g., User –> makes –> Order)

</body></html><!--EndFragment-->
</body>
</html>