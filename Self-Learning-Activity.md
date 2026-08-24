# Self-Learning Activity – Software Engineering and Architecture

## 1. DevOps

### 1.1 Introduction to DevOps

DevOps is a software development approach that combines cultural practices, development methodologies, automation, and tools to improve collaboration between software development and IT operations teams. The term DevOps is derived from “Development” and “Operations”. Traditionally, development and operations teams often worked separately. Developers focused on creating and modifying software, while operations teams were responsible for deploying, maintaining, and monitoring the software. This separation could lead to communication gaps, delays, and deployment problems. DevOps aims to remove these barriers by encouraging collaboration, shared responsibility, automation, continuous feedback, and frequent software delivery. Under a DevOps model, teams work across the entire application lifecycle, including development, testing, deployment, and operations.The main objective of DevOps is to enable organizations to deliver software faster and more reliably while maintaining quality, security, and stability. Important DevOps practices include Continuous Integration (CI), Continuous Delivery (CD), Infrastructure as Code (IaC), automated testing, monitoring, and logging. Therefore, DevOps is not simply a collection of tools. It is a combination of culture, practices, and technologies that helps organizations improve the speed, reliability, and efficiency of software delivery.

### 1.2 Principles of DevOps

DevOps is based on several principles that promote collaboration, automation, continuous improvement, and reliable software delivery.

1. Collaboration and Communication
Development, operations, testing, security, and other relevant teams work together instead of operating in isolated groups. Continuous communication helps reduce misunderstandings and delays.

2. Automation
Repetitive and manual tasks such as building, testing, deployment, configuration, and infrastructure management are automated wherever possible. Automation improves speed, consistency, and reliability.

3. Continuous Integration
Developers frequently integrate their code changes into a shared repository. Automated builds and tests help identify integration problems and defects at an early stage.

4. Continuous Delivery
Software is kept in a release-ready state through automated build, testing, and deployment processes. This allows organizations to release software more frequently and reliably.

5. Continuous Monitoring and Feedback
Applications and infrastructure are continuously monitored to identify performance issues, failures, and other problems. Feedback from monitoring and users is used to improve the software.

6. Shared Responsibility
Teams share responsibility for the quality, security, reliability, and performance of the software throughout its lifecycle rather than considering these responsibilities to belong to only one team.

7. Continuous Improvement
DevOps encourages teams to regularly evaluate their processes, learn from failures, and make improvements to increase efficiency, quality, and reliability.

8. Security Integration
Security considerations are incorporated throughout the software lifecycle rather than being treated as a separate activity performed only at the end. When security is integrated into DevOps practices, it is commonly referred to as DevSecOps.

### 1.3 DevOps Lifecycle

The DevOps lifecycle is a continuous process in which software moves through different stages from planning and development to deployment, operation, monitoring, and feedback. Unlike a traditional sequential process, the DevOps lifecycle forms a continuous loop, allowing teams to repeatedly develop, deliver, monitor, and improve software.

The major stages of the DevOps lifecycle are:

1. Plan
Requirements are identified, tasks are planned, priorities are defined, and development activities are organized.

2. Code
Developers write and manage the source code required to implement the planned features and requirements.

3. Build
Source code is compiled, packaged, and prepared for testing and deployment. Automated build processes help ensure consistency.

4. Test
Automated and manual tests are performed to identify defects and verify that the software meets its requirements.

5. Release
The tested software is prepared and approved for deployment. Release processes help ensure that the correct version is delivered.

6. Deploy
The application is deployed to the required environment. Automation can make deployments faster and more consistent.

7. Operate
The application and supporting infrastructure are maintained in the production environment to ensure availability and reliability.

8. Monitor
Application performance, infrastructure, logs, errors, and other metrics are continuously monitored. The collected information provides feedback for further planning and improvement.

The stages are interconnected and continuously repeated. Feedback obtained from testing, operations, monitoring, and users can be used to improve future development activities.

DevOps Lifecycle Flow:

Plan → Code → Build → Test → Release → Deploy → Operate → Monitor
↑                                                       ↓
└──────────────────── Continuous Feedback ──────────────┘

### 1.4 DevOps Practices

DevOps practices are methods used by organizations to improve software development, testing, deployment, and operations. Some of the important DevOps practices are:

1. Continuous Integration (CI)
Developers frequently integrate code changes into a shared repository. Automated builds and tests are used to detect problems early.

2. Continuous Delivery (CD)
Code changes are automatically built, tested, and prepared for release so that software can be deployed reliably whenever required.

3. Continuous Deployment
In continuous deployment, changes that successfully pass the required automated checks are automatically deployed to the production environment.

4. Infrastructure as Code (IaC)
Infrastructure such as servers, networks, and configurations is managed using code or configuration files. This makes infrastructure setup repeatable and easier to manage.

5. Automated Testing
Automated tests are used to verify software functionality and identify defects quickly. This reduces dependence on repetitive manual testing.

6. Continuous Monitoring
Applications, infrastructure, performance, availability, and system logs are continuously monitored to detect problems and provide feedback.

7. Version Control
Source code and other important files are managed using version control systems. This allows teams to track changes, collaborate, and restore previous versions when necessary.

8. Configuration Management
System and application configurations are managed in a consistent and controlled manner across different environments.

9. Containerization
Applications and their dependencies can be packaged into containers, allowing them to run consistently across different environments.

10. Collaboration and Communication
Development, operations, testing, security, and other teams communicate and collaborate throughout the software lifecycle to improve delivery and reliability.

### 1.5 Continuous Integration and Continuous Delivery

Continuous Integration (CI) and Continuous Delivery (CD) are important DevOps practices that help organizations automate and improve the software delivery process.

### Continuous Integration (CI)

Continuous Integration is the practice of frequently integrating code changes from multiple developers into a shared repository. Whenever new code is integrated, automated build and testing processes can be triggered to identify errors and integration problems early. The typical CI process is: Developer Code → Version Control → Automated Build → Automated Tests → Feedback.

Benefits of CI include:

- Early detection of defects and integration problems
- Reduced integration conflicts
- Faster development feedback
- Improved software quality
- More reliable builds

### Continuous Delivery (CD)

Continuous Delivery is the practice of automatically building, testing, and preparing software so that it is maintained in a release-ready state. After successfully passing the required checks, the software can be deployed to production through a controlled release process.

A simplified CD process is: Code → Build → Test → Package → Release-Ready Software → Deployment.

Benefits of CD include:

- Faster and more reliable software releases
- Reduced manual deployment effort
- Consistent release processes
- Lower risk associated with software releases
- Ability to deliver updates more frequently

### Continuous Deployment

Continuous Deployment goes one step further than Continuous Delivery. In continuous deployment, successfully tested changes are automatically deployed to the production environment without requiring a separate manual release decision.

Therefore:

CI = Frequently integrate and test code.

Continuous Delivery = Keep software ready for release.

Continuous Deployment = Automatically deploy validated changes to production.

### 1.6 Benefits of DevOps

DevOps provides several benefits by improving collaboration, automation, software quality, and the speed of software delivery.

1. Faster Software Delivery
Automation and continuous development practices allow organizations to develop, test, and release software more quickly.

2. Improved Collaboration
Development, operations, testing, security, and other teams work together with shared responsibilities, reducing communication gaps.

3. Better Software Quality
Continuous integration, automated testing, and continuous feedback help identify and resolve defects earlier.

4. Increased Reliability
Automated and standardized processes reduce human errors and make software deployment and infrastructure management more consistent.

5. Faster Problem Resolution
Continuous monitoring and feedback help teams detect problems quickly and respond to them effectively.

6. Efficient Use of Resources
Automation reduces repetitive manual work, allowing teams to focus on more valuable development and improvement activities.

7. Improved Customer Satisfaction
Frequent and reliable software updates allow organizations to respond more quickly to customer requirements and feedback.

8. Better Scalability
Automation and Infrastructure as Code make it easier to manage and scale applications and infrastructure as requirements change.

9. Enhanced Security
Security practices can be integrated throughout the software lifecycle, helping teams identify and address security issues earlier.

10. Continuous Improvement
Monitoring, feedback, and regular evaluation allow teams to continuously improve their development and operational processes.

### 1.7 DevOps Tools

DevOps involves different categories of tools that support software development, testing, integration, deployment, infrastructure management, monitoring, and collaboration.

| Category | Purpose | Examples |
| ----------------- | -------------------------------------- | --------------------- |
| Version Control | Manage and track source-code changes | Git, GitHub, GitLab |
| Project Management | Plan and track development work | Jira, Azure Boards |
| Continuous Integration / Continuous Delivery | Automate building, testing, and delivery | Jenkins, GitHub Actions |
| Containerization | Package applications and dependencies | Docker |
| Container Orchestration | Manage containerized applications | Kubernetes |
| Infrastructure as Code | Define and manage infrastructure using code | Terraform, AWS CloudFormation |
| Configuration Management | Automate system configuration | Ansible |
| Monitoring | Monitor applications and infrastructure | Prometheus, Grafana |
| Cloud Platforms | Provide scalable infrastructure and services | AWS, Microsoft Azure, Google Cloud |
| Collaboration | Support team communication and coordination | Slack, Microsoft Teams |

These tools support different stages of the DevOps lifecycle. Organizations normally select tools based on their project requirements, technology stack, infrastructure, security needs, and team practices.

## 2. JIRA

### 2.1 Introduction to JIRA

JIRA is a project management and issue-tracking tool developed by Atlassian. It is widely used by software development teams to plan, track, manage, and report work throughout the software development lifecycle.JIRA supports Agile methodologies such as Scrum and Kanban. It allows teams to manage requirements, user stories, tasks, bugs, backlogs, and sprints in an organized manner. In a typical software project, work can be represented as issues and organized according to their priority, status, assignee, and type. Teams can use boards to visualize work and track its progress from creation to completion.JIRA also provides features such as workflows, dashboards, reports, project tracking, and integration with other development tools. These capabilities help teams improve transparency, collaboration, and control over project activities. Therefore, JIRA can be used as a central platform for managing software-development work and tracking its progress from planning through completion.

### 2.2 Features of JIRA

JIRA provides several features that support project management and Agile software development:

1. Issue Tracking
Teams can create and track different types of work items such as tasks, bugs, stories, and other issues.

2. Backlog Management
Product requirements and pending work can be organized in a backlog and prioritized according to project needs.

3. Scrum Boards
Scrum teams can visualize their work, organize tasks into sprints, and track sprint progress.

4. Kanban Boards
Kanban boards provide a visual representation of work and allow teams to monitor the movement of tasks through different stages.

5. Sprint Management
Teams can plan, start, monitor, and complete time-boxed development iterations called sprints.

6. Workflows
Workflows define the sequence of statuses through which an issue moves, such as To Do, In Progress, In Review, and Done.

7. Reports and Dashboards
JIRA provides reports and dashboards that help teams monitor project progress, workload, sprint performance, and other project information.

8. User Story and Requirement Management
Requirements can be represented and tracked using issues such as user stories and tasks.

9. Prioritization and Assignment
Work items can be assigned to team members and prioritized according to their importance.

10. Integration
JIRA can integrate with other development, collaboration, source-control, and CI/CD tools to support a connected software development workflow.

### 2.3 JIRA in Agile Project Management

JIRA supports Agile project management by helping teams plan work, manage backlogs, organize sprints, track progress, and monitor project performance. In Scrum-based projects, JIRA can be used to manage the Product Backlog, create and prioritize user stories, divide work into sprints, assign tasks to team members, and track the progress of each sprint. A typical Agile workflow in JIRA can be represented as: Product Backlog → Sprint Planning → Sprint → Development & Testing → Review → Done.

The major uses of JIRA in Agile project management are:

1. Product Backlog Management
Product requirements, user stories, tasks, and bugs can be maintained in a centralized backlog and prioritized according to business value.

2. Sprint Planning
Selected backlog items can be added to a sprint based on the team's capacity and sprint goals.

3. Task Assignment
Work items can be assigned to specific team members, making responsibilities clear.

4. Progress Tracking
Boards provide a visual representation of work and allow the team to monitor the status of issues during a sprint.

5. Issue and Bug Tracking
Defects and other issues can be recorded, assigned, prioritized, and tracked until they are resolved.

6. Sprint Monitoring
Teams can use reports and charts to monitor sprint progress and identify potential delays or problems.

7. Collaboration and Transparency
Team members and stakeholders can view the status and progress of work, improving communication and project visibility.

8. Continuous Improvement
Information from completed sprints and Agile reports can be used by teams to identify areas for improvement in future sprints.

### 2.4 JIRA Workflow

A JIRA workflow represents the sequence of statuses through which an issue moves during its lifecycle. It helps teams define and visualize how work progresses from creation to completion. A basic JIRA workflow can be represented as: Backlog → To Do → In Progress → In Review → Testing → Done. The exact workflow can be customized according to the requirements of a project.

The main stages are:

- Backlog: The work item has been identified but has not yet been selected for immediate work.
- To Do: The work has been planned and is ready to be started.
- In Progress: A team member is actively working on the issue.
- In Review: The completed work is being reviewed.
- Testing: The work is being tested to verify that it meets the required criteria.
- Done: The work has been completed and satisfies the project's completion requirements.

A workflow provides visibility into the current state of work and helps teams identify bottlenecks or delays.

### 2.5 Advantages and Limitations of JIRA

JIRA provides several advantages for software development and project management, but it also has certain limitations.

### Advantages of JIRA

1. **Centralized Project Management**
JIRA provides a common platform for managing requirements, tasks, bugs, sprints, and project information.

2. **Agile Support**
It provides features for Scrum and Kanban methodologies, including backlogs, boards, and sprint management.

3. **Better Visibility**
Boards, dashboards, and reports allow team members and stakeholders to monitor project progress.

4. **Effective Issue Tracking**
Issues and bugs can be recorded, prioritized, assigned, and tracked until completion.

5. **Customization**
Workflows, issue types, fields, and project configurations can be customized according to project requirements.

6. **Integration**
JIRA can be integrated with source-control, CI/CD, communication, and other development tools.

### Limitations of JIRA

1. **Learning Curve**
The large number of features and configuration options can make JIRA difficult for new users to learn.

2. **Complex Configuration**
Setting up customized workflows, permissions, and project structures may require additional knowledge and administration.

3. **Can Be Overwhelming for Small Projects**
The extensive functionality may be unnecessary for very small teams or simple projects.

4. **Cost Considerations**
Organizations may need to select an appropriate subscription plan based on team size and required features.

5. **Maintenance and Administration**
Larger JIRA environments may require dedicated administration to maintain workflows, permissions, integrations, and configurations.

Overall, JIRA is particularly useful for software teams that require detailed issue tracking and Agile project management, although its extensive features may introduce additional complexity.

## 3. Agile vs DevOps

### 3.1 Agile

Agile is an iterative and incremental approach to software development in which software is developed and delivered in small, manageable increments. It emphasizes customer collaboration, frequent delivery of working software, adaptability to changing requirements, and continuous feedback.Instead of developing the entire system in one long cycle, Agile divides the work into smaller iterations. In Scrum, these iterations are called sprints. At the end of each iteration, a working increment of the software is produced and feedback can be incorporated into subsequent iterations.

The main characteristics of Agile are:

- Iterative and incremental development
- Frequent delivery of working software
- Customer and stakeholder collaboration
- Adaptability to changing requirements
- Continuous feedback
- Cross-functional teamwork
- Regular review and improvement

Agile focuses primarily on helping teams develop software effectively while responding quickly to changing customer and business requirements.

### 3.2 DevOps

DevOps is an approach that combines development and operations practices to improve the speed, reliability, and efficiency of software delivery. It promotes collaboration, automation, continuous integration, continuous delivery, monitoring, and shared responsibility throughout the software lifecycle. DevOps extends collaboration beyond software development by involving development, operations, testing, security, and other relevant teams in the delivery and operation of software.

The main characteristics of DevOps are:

- Collaboration between development and operations
- Automation of software delivery processes
- Continuous Integration and Continuous Delivery
- Automated testing
- Continuous monitoring and feedback
- Infrastructure as Code
- Shared responsibility
- Continuous improvement

DevOps focuses primarily on improving the complete software delivery and operational lifecycle, from development through deployment and ongoing operation.

### 3.3 Agile vs DevOps – Comparison

| Parameter | Agile | DevOps |
| --------------- | -------------------------------- | ------------------------------------------- |
| Primary Focus | Iterative software development | Complete software delivery and operations |
| Main Objective | Deliver valuable software frequently and respond to changing requirements | Deliver software faster, reliably, and continuously |
| Scope | Primarily focuses on development and project management | Covers development, testing, deployment, operations, and monitoring |
| Development Method | Iterations or sprints | Continuous development and delivery |
| Collaboration | Encourages collaboration among development team, customers, and stakeholders | Encourages collaboration among development, operations, testing, security, and other teams |
| Automation | Useful but not mandatory for all Agile practices | A major component of DevOps |
| Testing | Testing is performed continuously during development | Testing is heavily integrated and automated within the delivery pipeline |
| Deployment | Deployment may occur after iterations | Frequent or continuous deployment is supported |
| Feedback | Mainly customer and team feedback | Customer, application, infrastructure, and operational feedback |
| Infrastructure | Not a primary focus | Infrastructure management and automation are important |
| Monitoring | Not a central Agile practice | Continuous monitoring is an important DevOps practice |
| Key Benefit | Flexibility and responsiveness to changing requirements | Faster, reliable, and repeatable software delivery |

### 3.4 Relationship Between Agile and DevOps

Agile and DevOps are complementary approaches rather than competing methodologies. Agile primarily focuses on improving the way software is planned and developed, while DevOps extends collaboration and automation across the complete software delivery and operational lifecycle. Agile encourages teams to work in short iterations, obtain frequent feedback, and adapt to changing requirements. DevOps supports these goals by providing practices and automation that allow the software produced by Agile teams to be tested, deployed, monitored, and improved efficiently. The relationship can be summarized as: Agile → Plan and develop software iteratively. DevOps → Build, test, deploy, operate, and monitor software continuously. Together, Agile and DevOps can help organizations achieve faster feedback, improved collaboration, higher software quality, and more frequent and reliable software delivery.Therefore, Agile can be viewed as an approach that helps teams develop the right software through iterative collaboration, while DevOps helps those teams deliver and operate the software efficiently and continuously.

## 4. Case Study of JIRA and Asana in Real Projects

### 4.1 Introduction

A project management tool helps teams organize requirements, assign work, monitor progress, communicate with team members, and track the completion of project activities. JIRA and Asana are two widely used project management platforms, although they are designed with somewhat different use cases and workflows in mind. JIRA is strongly oriented toward software development and provides features such as issue tracking, Agile boards, backlogs, sprints, workflows, and development-oriented reporting. Asana is a general project and work-management platform that can be used by software teams as well as teams involved in marketing, operations, design, business, and other activities. The following case study considers a realistic software project in which a team is developing an online shopping application. It demonstrates how the same type of project work can be organized using JIRA and Asana.

### 4.2 JIRA – Capgemini Case Study

Capgemini is a global technology and consulting organization that adopted Atlassian tools, including JIRA and Confluence, to support its product teams. Capgemini needed a solution that could improve transparency and allow product teams to respond more quickly to customer needs. The organization migrated from existing tools to JIRA and Confluence to support software development and collaboration. JIRA is used by Capgemini's product and marketing teams to plan roadmaps and prioritize requests from pre-sales and account teams. Confluence is used to store product requirements, meeting information, and onboarding documentation.The use of Atlassian tools provided a central platform through which distributed teams could coordinate their work, access information, and align on goals. The rollout also expanded rapidly as additional teams adopted the platform. This case demonstrates how JIRA can be used in a large organization to support product planning, requirement management, prioritization, collaboration, and software-development activities.

### 4.3 Asana – New Relic Case Study

New Relic, a technology company focused on observability and software performance, uses Asana to improve project and work management across teams. Before standardizing its work management, different teams used Asana along with spreadsheets, email, chat, and other tools. This made it difficult to maintain visibility of project status and created challenges in cross-functional collaboration. New Relic expanded its use of Asana to centralize work management and improve visibility. The organization used project templates, standardized processes, and integrations with other tools to make project coordination more consistent. Asana helped teams improve alignment around planning, expectations, and handoffs. The organization also reported saving 282 workdays per year by reducing time spent coordinating work and consolidating communication. This case demonstrates how Asana can be used in a technology organization to centralize project management, improve cross-functional collaboration, standardize workflows, and increase visibility of work.

### 4.4 JIRA vs Asana

| Parameter | JIRA | Asana |
| --------------------- | ----------------------------------------- | ------------------------------------- |
| Primary Orientation | Software development and issue tracking | General project and work management |
| Agile Support | Strong support for Scrum and Kanban | Supports project planning and Agile-style workflows |
| Issue Tracking | Extensive issue and bug tracking capabilities | Task-oriented tracking |
| Backlog Management | Strong and development-oriented | Can be managed through project and task structures |
| Sprint Management | Dedicated Agile sprint features | Can support iterative planning through project/task management |
| Workflow Customization | Highly customizable development workflows | Flexible task and project workflows |
| User Stories | Commonly used for software requirements | Can be represented using tasks |
| Bug Tracking | Dedicated issue-tracking capabilities | Bugs can be managed as tasks |
| Reporting | Strong software-development and Agile reporting | Project and work-management reporting |
| Best Suited For | Software development teams and Agile projects | Cross-functional teams and general project management |
| Learning Curve | Can be higher because of its extensive development features | Generally easier for general task and project management |

### 4.5 Key Observations

The case study shows that both JIRA and Asana can be used to organize and monitor software-project activities, but their strengths differ. JIRA provides deeper support for software-development workflows, Agile practices, issue tracking, sprint management, and bug management. It is particularly suitable when detailed development tracking is required. Asana provides a flexible task and project-management environment that can be useful for software teams as well as cross-functional teams working across development, design, business, marketing, and operations. Therefore, the choice between JIRA and Asana depends on the nature of the project, the team's working methodology, the level of development-specific tracking required, and the complexity of the project-management process.

## 5. Effective User Stories and Acceptance Criteria

### 5.1 What is a User Story?

A user story is a short and simple description of a software requirement written from the perspective of the person who will use the system. It describes what the user wants to accomplish and why the functionality is valuable. User stories are commonly used in Agile development to represent requirements in a way that is easy for developers, testers, customers, and other stakeholders to understand. A user story generally follows the format: As a [type of user], I want [goal or functionality], so that [benefit or reason]. For example: “As a customer, I want to search for products by name so that I can quickly find the product I need.” A good user story focuses on the user's need and the value provided by the functionality rather than describing technical implementation details.

### 5.2 Structure of a User Story

A user story consists of three main elements:

1. User or Role
Identifies who requires the functionality.

2. Goal or Requirement
Describes what the user wants the system to do.

3. Benefit or Value
Explains why the functionality is important to the user.

The standard structure is: As a [user/role], I want [goal], so that [benefit]. Example: As a customer, I want to save products to a wishlist, so that I can easily find and purchase them later. User stories may also contain additional information such as acceptance criteria, priority, estimates, and related tasks.

### 5.3 INVEST Principles

The INVEST model provides guidelines for writing effective user stories. INVEST stands for:

| Principle | Meaning |
| ------------- | -------------------------------------------------------------------- |
| Independent | The story should be as independent as possible from other stories. |
| Negotiable | The story should describe a requirement without unnecessarily prescribing the implementation. |
| Valuable | The story should provide clear value to the user or customer. |
| Estimable | The development team should be able to estimate the effort required. |
| Small | The story should be small enough to be completed within a reasonable iteration. |
| Testable | The story should have clear conditions that allow the team to verify whether it has been completed successfully. |

Following the INVEST principles helps Agile teams create clear, manageable, and valuable user stories.

### 5.4 What are Acceptance Criteria?

Acceptance criteria are a set of conditions that a user story must satisfy to be considered complete and accepted by the customer, product owner, or other relevant stakeholder.

Acceptance criteria:

- Define the expected behavior of the functionality.
- Clarify the scope of the user story.
- Provide a basis for testing.
- Reduce ambiguity between stakeholders and the development team.
- Help determine whether the completed work meets the requirement.

Acceptance criteria should be clear, specific, measurable, and testable. A common format for expressing acceptance criteria is: Given [initial condition], When [action or event],Then [expected result].

Example: User Story: “As a customer, I want to log in using my registered email and password so that I can securely access my account.”

Acceptance Criteria:

Given that the customer has a registered account, When the customer enters a valid email and password, Then the system should successfully log the customer in.

Given that the customer enters an incorrect password, When the login form is submitted, Then the system should display an appropriate error message.

### 5.5 Types of Acceptance Criteria

Acceptance criteria can be expressed in different ways depending on the project and team's requirements.

1. Scenario-Based Acceptance Criteria
These describe system behavior using specific scenarios. The Given-When-Then format is commonly used.

2. Rule-Based Acceptance Criteria
These define rules or conditions that the system must satisfy.

3. Checklist-Based Acceptance Criteria
These provide a list of conditions that must be completed before the user story can be considered complete.

The selected format should make the expected behavior clear and allow the requirement to be verified objectively.

### 5.6 Examples

### Example 1 – Product Search

User Story: “As a customer, I want to search for products by keyword so that I can quickly find products that I am interested in.”

Acceptance Criteria:

- The user should be able to enter a search keyword.
- The system should display products matching the keyword.
- The search should return an appropriate result when matching products exist.
- The system should display a suitable message when no matching products are found.

### Example 2 – Online Appointment Booking

User Story: “As a customer, I want to book an available appointment so that I can receive a service at a convenient time.”

Acceptance Criteria:

- The system should display available appointment slots.
- The user should be able to select an available slot.
- The system should prevent two users from booking the same slot.
- The system should display a booking confirmation after successful booking.

### Good vs Poor User Story

Poor User Story: “Create a search API using a database query.” This describes a technical implementation rather than a user requirement.

Better User Story: “As a customer, I want to search for products by keyword so that I can quickly find the products I need.” The second version clearly identifies the user, required functionality, and value while leaving implementation details to the development team.

## 6. Advanced Requirement Elicitation Techniques

### 6.1 Introduction

Requirement elicitation is the process of discovering, understanding, documenting, and validating the needs and expectations of stakeholders for a software system. Advanced elicitation techniques are useful when requirements are complex, stakeholders have different expectations, or users may not be able to clearly describe all their needs. Two important techniques are interviews and ethnography. Interviews obtain information directly from stakeholders through structured or semi-structured discussions, while ethnography involves observing users in their real working environment to understand their actual behavior and activities.

### 6.2 Interviews

Interviews are one of the most commonly used requirement elicitation techniques. In an interview, a requirements engineer or analyst communicates directly with stakeholders to understand their needs, problems, expectations, and existing processes.

Interviews can be:

- Structured: The interviewer follows a predefined set of questions.
- Semi-structured: The interviewer uses prepared questions but can ask additional questions based on the discussion.
- Unstructured: The discussion is more open-ended and allows stakeholders to explain their experiences freely.

### Steps in Conducting an Interview

1. Identify the relevant stakeholders.
2. Define the objectives of the interview.
3. Prepare appropriate questions.
4. Conduct the interview and record important information.
5. Analyze and organize the collected information.
6. Clarify ambiguous or conflicting requirements.
7. Validate the identified requirements with stakeholders.

### Advantages of Interviews

- Provides direct interaction with stakeholders.
- Allows detailed information to be collected.
- Clarifications can be obtained immediately.
- Helps identify stakeholder expectations and concerns.

### Limitations of Interviews

- Can be time-consuming when many stakeholders are involved.
- Stakeholders may forget important details.
- Responses may be influenced by personal opinions or assumptions.
- Poorly prepared questions can result in incomplete requirements.

### Interview Example

For a hospital management system, an analyst could interview doctors, nurses, reception staff, and administrators to understand how appointments, patient records, billing, and other activities are currently handled.

### 6.3 Ethnography

Ethnography is a requirement elicitation technique in which the analyst observes users in their actual working environment to understand how they perform tasks, interact with systems, communicate with others, and handle problems.

Unlike interviews, which depend primarily on what users say they do, ethnography focuses on observing what users actually do in their normal environment.

### Steps in Ethnographic Elicitation

1. Identify the users and environment to be studied.
2. Define the activities and processes that need to be understood.
3. Observe users while they perform their normal tasks.
4. Record relevant activities, interactions, problems, and workarounds.
5. Analyze the observations to identify implicit and explicit requirements.
6. Validate the findings with users and other stakeholders.

### Advantages of Ethnography

- Reveals requirements that users may not explicitly mention.
- Provides insight into actual workflows and user behavior.
- Helps identify inefficiencies and workarounds.
- Useful for understanding complex real-world processes.

### Limitations of Ethnography

- Can require significant time and effort.
- The presence of an observer may influence user behavior.
- Observations may be difficult to interpret objectively.
- Privacy and confidentiality considerations may need to be addressed.

### Ethnography Example

For a hospital management system, an analyst could observe how nurses record patient information, check schedules, communicate with doctors, and update records during their normal work. This may reveal practical requirements that may not emerge from interviews alone.

### 6.4 Comparison of Interviews and Ethnography

| Parameter | Interviews | Ethnography |
| --------------- | ------------------------------------- | -------------------------------------------------- |
| Main Approach | Direct discussion with stakeholders | Observation of users in their actual environment |
| Source of Information | What stakeholders describe | What users actually do and experience |
| Interaction | High | Usually limited during observation |
| Time Required | Generally lower | Can be relatively high |
| Hidden Requirements | May not always reveal them | More likely to identify implicit requirements |
| User Behavior | Based mainly on reported behavior | Based on observed behavior |
| Best Suited For | Understanding opinions, expectations, and stated requirements | Understanding real workflows, practices, and user behavior |
| Main Challenge | Incomplete or subjective responses | Time, interpretation, and observation effects |

### 6.5 Advantages and Limitations

Interviews and ethnography provide different perspectives and can complement each other during requirement elicitation. Interviews are particularly useful for understanding what stakeholders want, what problems they experience, and what they expect from the proposed system. Ethnography is useful for understanding actual workflows, user behavior, and requirements that may not be consciously recognized or clearly expressed by users. Using both techniques together can provide a more complete understanding of requirements. For example, an analyst can first interview users to understand their expectations and then observe their actual activities to identify differences between stated requirements and real-world practices.

## 7. Requirement Traceability Matrix (RTM)

### 7.1 Introduction

A Requirement Traceability Matrix (RTM) is a document used to establish and maintain relationships between software requirements and other development and testing artifacts. It helps ensure that every requirement is considered during design, development, and testing. Requirements can be traced forward from their original source to implementation and test cases, and they can also be traced backward from test cases to the requirements they verify. A typical RTM can establish relationships between: Requirement → Design → Implementation → Test Case → Test Result.

### 7.2 Purpose of RTM

The main purposes of a Requirement Traceability Matrix are:

1. Ensure that all requirements are addressed during development.
2. Verify that each requirement has corresponding test coverage.
3. Identify missing or incomplete requirements.
4. Support impact analysis when requirements change.
5. Improve communication between development, testing, and other stakeholders.
6. Provide evidence that requirements have been verified.
7. Help maintain consistency between requirements and software artifacts.
8. Support project quality and compliance activities.

### 7.3 Components of RTM

An RTM can contain different columns depending on the project and its traceability requirements. Common components include:

| Component | Description |
| ---------------- | ----------------------------------------------- |
| Requirement ID | Unique identifier assigned to the requirement |
| Requirement Description | Description of what the system must provide |
| Requirement Source | Stakeholder, document, business need, or other source from which the requirement originated |
| Design Reference | Design component associated with the requirement |
| Implementation Reference | Development component or module implementing the requirement |
| Test Case ID | Test case used to verify the requirement |
| Test Result | Result of testing the requirement |
| Status | Current state of the requirement, such as Planned, Implemented, or Tested |

The exact structure of an RTM may vary depending on the project, organization, and level of traceability required.

### 7.4 Sample RTM

The following is a sample Requirement Traceability Matrix for a generic online shopping application:

| Requirement ID | Requirement | Source | Design Reference | Implementation | Test Case ID | Status |
| -------- | -------------------------------------------- | ---------------------- | ------------------------ | --------------------- | ------- | -------- |
| REQ-01 | User should be able to register an account | Customer Requirement | User Management Module | Registration Module | TC-01 | Tested |
| REQ-02 | User should be able to log in securely | Customer Requirement | Authentication Module | Login Module | TC-02 | Tested |
| REQ-03 | User should be able to search for products | Customer Requirement | Product Search Module | Search Module | TC-03 | Tested |
| REQ-04 | User should be able to add products to the shopping cart | Customer Requirement | Cart Module | Cart Module | TC-04 | Implemented |
| REQ-05 | User should be able to place an order | Business Requirement | Order Management Module | Order Module | TC-05 | Implemented |
| REQ-06 | System should provide order confirmation | Business Requirement | Order Confirmation Module | Notification Module | TC-06 | Planned |

The RTM demonstrates how each requirement can be traced to its source, design component, implementation area, and corresponding test case.

### 7.5 Benefits of RTM

The major benefits of using an RTM include:

- Complete requirement coverage.
- Better test coverage and verification.
- Easier identification of missing requirements or test cases.
- Improved impact analysis when requirements change.
- Better communication among stakeholders, developers, and testers.
- Improved project documentation.
- Greater visibility into the implementation and testing status of requirements.
- Support for quality assurance and compliance.

## 8. Requirement Management Tools

### 8.1 Introduction

Requirement management is the process of documenting, organizing, tracking, prioritizing, analyzing, and controlling software requirements throughout the software development lifecycle. Requirement management tools provide a centralized environment for storing requirements and maintaining relationships between requirements and other project artifacts. They also support collaboration, versioning, traceability, change management, and impact analysis. Such tools are particularly useful for large and complex projects where requirements may change frequently and need to be tracked throughout development and testing.

### 8.2 IBM DOORS

IBM Engineering Requirements Management DOORS is a requirements management tool used to capture, organize, analyze, trace, and manage requirements throughout the lifecycle of a project. It provides a structured environment in which requirements can be documented and related to other requirements and project artifacts. This helps teams maintain consistency and traceability as the system evolves. IBM DOORS is particularly useful for projects with large numbers of requirements, complex relationships between requirements, strict traceability needs, and controlled change processes.

It can support requirements activities such as:

- Capturing and documenting requirements.
- Organizing requirements in a structured manner.
- Establishing traceability relationships.
- Managing requirement changes.
- Performing impact analysis.
- Maintaining requirement history and versions.
- Supporting collaboration among stakeholders.

### 8.3 Features of IBM DOORS

Important features associated with IBM DOORS include:

1. Requirement Management
Requirements can be captured, organized, reviewed, and maintained in a structured environment.

2. Traceability
Relationships can be established between requirements and other project artifacts to support end-to-end traceability.

3. Change Management
Changes to requirements can be managed and evaluated throughout the project lifecycle.

4. Impact Analysis
Traceability relationships help teams understand which components or artifacts may be affected when a requirement changes.

5. Version and History Management
Changes to requirements can be tracked to maintain an appropriate history of requirement evolution.

6. Collaboration
Different stakeholders can participate in requirement review and management activities.

7. Requirement Organization
Large sets of requirements can be organized into structured groups and hierarchies.

8. Support for Complex Projects
Requirements management and traceability capabilities are useful for large projects involving complex systems and strict documentation requirements.

### 8.4 Benefits of Requirement Management Tools

Requirement management tools provide the following benefits:

- Centralized storage of requirements.
- Improved requirement organization.
- Better stakeholder collaboration.
- End-to-end requirement traceability.
- Easier management of requirement changes.
- Faster impact analysis.
- Improved consistency and reduced ambiguity.
- Better visibility into requirement status.
- Improved support for testing and verification.
- Better documentation and auditability.
- Reduced risk of missing or overlooked requirements.

### 8.5 Other Requirement Management Tools

Several tools are available for managing software requirements. Examples include:

| Tool | General Purpose |
| ----------- | ----------------------------------------------------------------------------- |
| IBM DOORS | Requirements management and traceability, particularly for complex projects |
| Jama Connect | Requirements, risk, and traceability management |
| Siemens Polarion | Requirements and application lifecycle management |
| Azure DevOps | Work-item, requirement, development, and testing management |
| Jira | Agile project management, issue tracking, and requirement-related work management |

The appropriate tool depends on factors such as project size, traceability requirements, development methodology, collaboration needs, integrations, security requirements, and organizational processes.

## 9. Conclusion

This self-learning activity provided an overview of important concepts related to modern software engineering and project management. DevOps was studied as an approach that promotes collaboration, automation, continuous integration, continuous delivery, monitoring, and continuous improvement. JIRA was explored as an Agile project management and issue-tracking tool, followed by a comparison of Agile and DevOps and a case study illustrating the use of JIRA and Asana in software projects. The activity also covered effective user stories and acceptance criteria, including the INVEST principles, as well as advanced requirement elicitation techniques such as interviews and ethnography. The Requirement Traceability Matrix was studied as a method for maintaining relationships between requirements and development and testing artifacts. Finally, requirement management tools such as IBM DOORS were examined for their role in organizing, tracing, and managing requirements throughout the software development lifecycle. Overall, these concepts demonstrate how Agile practices, DevOps, project management tools, effective requirements engineering, and traceability can contribute to the successful development and delivery of software systems.

## 10. References

1. Amazon Web Services (AWS), “What is DevOps?”
<https://aws.amazon.com/devops/what-is-devops/>

2. Atlassian, “Introduction to Jira.”
<https://www.atlassian.com/software/jira/guides>

3. Atlassian, “Jira Software Documentation.”
<https://confluence.atlassian.com/jirasoftware>

4. Asana, “Get Started with Asana.”
<https://asana.com/resources/collections/getting-started-with-asana>

5. Asana, “Quick-start Guide to Asana.”
<https://help.asana.com/s/article/quick-start-guide-to-asana>

6. IBM, “Engineering Requirements Management DOORS Next Documentation.”
<https://www.ibm.com/docs/en/engineering-lifecycle-management-suite/doors-next>
