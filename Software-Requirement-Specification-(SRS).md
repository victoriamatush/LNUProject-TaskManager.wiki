# Software Requirements Specification (SRS) for TaskManager

## 1. Purpose

### 1.1. Definitions

- Task Manager: The application developed to facilitate comprehensive task management, enhancing teamwork and productivity.
- User: Individuals or teams utilizing the Task Manager to manage their projects and tasks.
- Management: Executives and decision-makers overseeing the implementation and adoption of the Task Manager within their organization.

### 1.2 Background

In response to the challenges faced by many teams in efficiently managing projects and tasks, the TaskManager is developed to address communication gaps, missed deadlines, and disorganized workflows. By providing a comprehensive task management solution, the TaskManager aims to improve productivity, enhance communication and collaboration, and bring structure to project workflows.

### 1.3 System Overview

The TaskManager is a web-based application accessible across various devices and platforms. It offers features for creating, assigning, tracking, and prioritizing tasks, as well as facilitating communication among team members. The system ensures clarity among all stakeholders by providing a centralized platform for managing tasks and projects.

### 1.4 References

Jira - https://www.atlassian.com/software/jira
Trello - https://trello.com/
Monday - https://monday.com/

## 2. Overall Description

### 2.1 Product Perspective

The TaskManager operates as a standalone system, yet it may integrate with existing organizational tools and platforms for enhanced functionality.

#### 2.1.1 System Interfaces

The TaskManager interfaces with web browsers (Chrome, Firefox, Safari, etc.) and operating systems (Windows, macOS, Linux, etc.).

#### 2.1.2 User Interfaces
The user interface comprises intuitive dashboards, task lists, calendars, and communication tools for seamless user interaction.

#### 2.1.3 Hardware Interfaces

The TaskManager requires standard hardware configurations compatible with modern web browsing.

#### 2.1.4 Software Interfaces

The application may integrate with APIs or plugins for additional functionality, such as calendar synchronization or file sharing.

#### 2.1.5 Communication Interfaces

Communication within the TaskManager occurs through real-time messaging, email notifications, and comments on tasks.

#### 2.1.6 Memory Constraints

The TaskManager optimizes memory usage for efficient performance across various devices.

### 2.2 Design Constraints

#### 2.2.1 Operations

The TaskManager operates on principles of simplicity, scalability, and user-friendliness.

#### 2.2.2 Site Adaptation Requirements

The TaskManager adapts to different organizational structures and workflows through customizable settings and configurations.

### 2.3 Product Functions

The TaskManager facilitates task creation, assignment, tracking, prioritization, and collaboration among team members.

### 2.4 User Characteristics

Users of the TaskManager range from project managers and team leaders to individual contributors, requiring varying levels of technical proficiency and familiarity with task management tools.

### 2.5 Constraints, Assumptions, and Dependencies

The development and deployment of the TaskManager are subject to time, technical, and scope constraints outlined in the project charter. Assumptions include user willingness to adopt new tools and management support for implementation.

## 3. Specific Requirements

### 3.1 External Interface Requirements

The TaskManager interfaces with users through web browsers and mobile applications, ensuring accessibility across devices.

### 3.2 Performance Requirements

The TaskManager must handle simultaneous user interactions, task updates, and data synchronization efficiently, without significant delays.

### 3.3 Logical Database Requirement

The TaskManager employs a relational database system to store task-related data, ensuring data integrity and accessibility.

### 3.4 Software System Attributes

#### 3.4.1 Reliability

The TaskManager ensures consistent performance and data accuracy, minimizing downtime and errors.

#### 3.4.2 Availability

The TaskManager is available 24/7, with regular maintenance windows communicated to users in advance.

#### 3.4.3 Security

The TaskManager employs encryption, authentication, and access controls to safeguard user data and privacy.

#### 3.4.4 Maintainability

The TaskManager architecture allows for seamless updates, bug fixes, and enhancements to meet evolving user needs.

#### 3.4.5 Portability

The TaskManager is compatible with various web browsers and operating systems, ensuring portability across devices.

### 3.5 Functional Requirements

#### 3.5.1 Functional Partitioning

The TaskManager functionality is partitioned into modules for task management, user administration, settings configuration, and reporting.

#### 3.5.2 Functional Description

**Logging In Use-Cases**

_User:_
1. As a user, I want to log in using my Google or Facebook account so that I do not have to remember a separate username and password for TaskManager.
2. As a user, I want to log in with my email and password so that I can access my tasks and projects.
3. As a user, I want to be able to recover my password in case I forget it so that I can regain access to my account.

_Admin:_
1. As an admin, I want to have the option to log in with enhanced security (like two-factor authentication) to protect the management settings.
2. As an admin, I want to be able to log in with my email and password to access admin-level settings and user management tools.

**Creating Tasks:**
1. As a user, I want to create a new task with a title and description so that I can clearly describe what needs to be done.
2. As a project manager, I want to assign tasks to team members so that everyone knows their responsibilities.
3. As a user, I want to set due dates and times for tasks so that the team can manage deadlines.
4. As a team member, I want to see tasks in a board view so that I can understand the project's progress.
5. As a user, I want to categorize tasks by priority so that the team can focus on what's most important.
6. As a user, I want to receive notifications when a task is assigned to me so that I can begin working on it immediately.
7. As a user, I want to be able to edit task details after creation in case there are changes or updates to the task.
8. As a team member, I want to move tasks to the 'Working On' category when I start them to keep the team updated on my progress.
9. As a project manager, I want to move tasks to 'Completed' once they're done to track project completion.
10. As a team member, I want tasks that are overdue to be flagged as 'Outdated' so we can address delays.

**Commenting and Collaboration:**
1. As a user, I want to comment on tasks to discuss details with team members.
2. As a project manager, I want to have a thread of comments on each task for centralized communication.

**Task Management:**
1. As a user, I want to filter tasks by due date to focus on immediate priorities.
2. As a team member, I want to see only the tasks assigned to me when I log in to manage my workload better.

**Project Management:**
1. As a project manager, I want to create project boards to organize tasks related to different projects.

**Notifications and Alerts:**
1. As a user, I want to receive alerts for upcoming task deadlines to manage my time effectively.
2. As a team leader, I want to set reminders for my team’s tasks so that they don’t miss deadlines.

**User Account and Profile Management:**
1. As a user, I want to update my profile details so that my team can contact me easily.
2. As an admin, I want to manage user accounts and permissions to maintain security and order within the app.

**Reporting and Analytics:**
1. As an executive, I want to generate reports on task progress so I can make informed decisions.

**Search and Filter:**
1. As a user, I want to search for tasks to quickly find what I am looking for.
2. As a project manager, I want to filter tasks by team member to assess individual workloads.

**Time Tracking:**
1. As a user, I want to log time spent on tasks to keep track of effort and productivity.
2. As a project manager, I want to see time logs for tasks to monitor project progress and workload.

**Integration with Other Systems:**
1. As a user, I want to sync tasks with my calendar (Google, Outlook, etc.) so that I can manage my schedule efficiently.
2. As an admin, I want to integrate with other tools (like Slack, Dropbox, etc.) for seamless workflow and data accessibility.
**Task Prioritization:**
1. As a user, I want to mark tasks as 'high priority' so that I can alert my team to focus on critical items first.
2. As a project manager, I want to rearrange tasks based on changing priorities to adapt to project demands.

**File Attachments and Links:**
1. As a user, I want to attach files to tasks so that all relevant information is in one place.
2. As a team member, I want to add links to task descriptions for easy access to external resources.

**Mobile Access and Management:**
1. As a mobile user, I want to access tasks on my phone so that I can work remotely.
2. As a user, I want to receive push notifications on my mobile device to stay informed on the go.

**Task Dependencies:**
1. As a project manager, I want to set dependencies between tasks to ensure proper project flow.
2. As a user, I want to be notified if a task I am waiting on is completed so that I can start my dependent task.

**User Groups and Permissions:**
1. As an admin, I want to create user groups to manage team permissions easily.
2. As a project manager, I want to customize access for each team member to ensure data security and relevance.

**Task Templates:**
1. As a user, I want to save task templates so that I can quickly create routine tasks.
2. As a project manager, I want to apply templates to new projects to save time on setup.

**Onboarding and Help Resources:**
1. As a new user, I want to access tutorials and help resources to learn how to use TaskManager effectively.
2. As an admin, I want to guide new team members through the onboarding process within TaskManager.

**Customization and Personalization:**
1. As a user, I want to personalize my dashboard to see the information that's most important to me.
2. As a user, I want to customize notification settings to control the frequency and types of alerts I receive.

**Search and Organization:**
1. As a user, I want advanced search options to filter tasks by multiple criteria.
2. As a user, I want to tag tasks for better organization and retrieval.

**Feedback and Improvement:**
1. As a user, I want to submit feedback on the TaskManager to suggest improvements.
2. As a project manager, I want to receive updates on new features and how they can improve project management.

**Collaboration Tools:**
1. As a user, I want to participate in polls or votes on tasks to make collaborative decisions.
2. As a team member, I want to see who is online for real-time collaboration.

**Task Archiving and History:**
1. As a user, I want to archive completed tasks to declutter the workspace while retaining history.
2. As a user, I want to view the change history of a task to track updates and changes over time.

#### 3.5.3 Control Description

Administrators wield significant control over the TaskManager system, managing user permissions, system configurations, and data management to ensure smooth operation and alignment with organizational policies. The control mechanisms within the TaskManager are designed to empower administrators while maintaining security and integrity.

**User Permissions Management:**
Administrators have the authority to define and manage user roles and permissions within the TaskManager. This includes granting or revoking access to specific features and functionalities based on the user's role within the organization. For instance, a project manager may have broader access rights compared to a team member, allowing them to create projects, assign tasks, and generate reports.

**System Configurations:**
Administrators can configure various settings and parameters within the TaskManager to tailor the system to the organization's requirements. This includes customizing workflows, defining task templates, configuring notification preferences, and setting up integrations with other tools or platforms used within the organization. System configurations ensure that the TaskManager aligns closely with the organization's existing processes and workflows, maximizing efficiency and adoption.

**Data Management:**
Administrators are responsible for overseeing data management within the TaskManager, including data input, storage, retrieval, and deletion. This involves defining data retention policies, managing user access to sensitive information, and ensuring compliance with data protection regulations such as GDPR or HIPAA. Additionally, administrators may perform data backups, audits, and archival procedures to safeguard against data loss or corruption.

**Audit Trails and Logging:**
The TaskManager maintains comprehensive audit trails and logging mechanisms to track user actions, system events, and data modifications. Administrators can access these logs to monitor system activity, investigate security incidents, and ensure accountability among users. Audit trails provide visibility into who accessed what information, when, and for what purpose, helping to enforce compliance and mitigate risks associated with unauthorized access or misuse.

**Security Measures:**
Administrators are responsible for implementing and maintaining robust security measures within the TaskManager to protect against unauthorized access, data breaches, and malicious activities. This includes enforcing strong authentication mechanisms, such as multi-factor authentication (MFA) or single sign-on (SSO), implementing encryption protocols to secure data in transit and at rest, and regularly updating security patches and software versions to address vulnerabilities. Administrators may also conduct security assessments and penetration tests to identify and remediate potential security weaknesses within the system.

### 3.6 Environment Characteristics

#### 3.6.1 Hardware

The TaskManager operates seamlessly on standard hardware configurations commonly found in modern workplaces, including desktop computers, laptops, tablets, and smartphones. It is designed to be lightweight and optimized for performance, ensuring smooth operation even on devices with limited processing power and memory. Additionally, the TaskManager's compatibility with a wide range of hardware setups allows for flexibility in user device choices, promoting accessibility and user adoption across diverse organizational environments.

#### 3.6.2 Peripherals

In addition to standard hardware configurations, the TaskManager may integrate with peripheral devices such as printers, scanners, and external storage devices to facilitate document management and collaboration. Integration with peripherals enables users to print task lists, scan documents directly into the TaskManager, and seamlessly attach files from external storage devices to tasks or projects. This enhances workflow efficiency by reducing the need for manual data entry and promoting centralized document storage within the TaskManager ecosystem. Moreover, compatibility with a variety of peripherals ensures versatility and convenience for users, regardless of their preferred document management methods or hardware setups.

#### 3.6.3 Users

Users interact with the TaskManager through various interfaces, including web browsers, mobile applications, and desktop clients. Each user is assigned a unique login credential, typically consisting of a username and password, to access the TaskManager system securely. User accounts may be categorized into different roles, such as administrators, project managers, team members, or guests, each with specific permissions and access levels tailored to their responsibilities within the organization.

Administrators have elevated privileges within the TaskManager system, allowing them to manage user accounts, configure system settings, and oversee data management processes. Project managers have authority over project-specific tasks and workflows, including task assignment, deadline management, and progress tracking. Team members interact with the TaskManager primarily to view assigned tasks, update task statuses, communicate with team members, and collaborate on project-related activities. Guests, such as external collaborators or clients, may have limited access to specific projects or tasks as determined by project managers or administrators.

User interactions with the TaskManager are guided by intuitive user interfaces designed for simplicity, efficiency, and ease of use. These interfaces may include dashboards displaying task lists, calendars, and project summaries, as well as interactive features such as task creation forms, comment sections, and notification settings. Additionally, the TaskManager provides comprehensive user support resources, including help documentation, tutorials, and customer support channels, to assist users in maximizing their productivity and effectiveness while using the platform.