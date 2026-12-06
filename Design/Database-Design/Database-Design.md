# Database Design
## Lost Time – Time Management and Productivity Tracking System

### 1. Introduction
The purpose of this document is to describe the database design of the Lost Time system. The database is planned to store and manage user information, activities, daily tasks, goals, and productivity records.

### 2. Database Objectives
- Store user account information.
- Record users' daily activities and time spent.
- Manage daily plans and tasks.
- Store personal goals and productivity information.
- Support statistics and lost-time analysis.
- Maintain data accuracy and consistency.

### 3. Main Database Entities

| Entity | Description |
|---|---|
| User | Stores user account and profile information. |
| Activity | Stores activities performed by users. |
| Task | Stores daily planned tasks and their status. |
| Goal | Stores users' productivity goals. |
| Notification | Stores notification preferences and records. |

### 4. Entity Relationships

- One user can have many activities.
- One user can create many tasks.
- One user can set multiple goals.
- One user can receive multiple notifications.

### 5. Database Structure

The proposed database tables include:

**User**
- user_id (Primary Key)
- username
- email
- password
- created_at

**Activity**
- activity_id (Primary Key)
- user_id (Foreign Key)
- activity_name
- start_time
- end_time
- duration

**Task**
- task_id (Primary Key)
- user_id (Foreign Key)
- task_name
- task_date
- status

**Goal**
- goal_id (Primary Key)
- user_id (Foreign Key)
- goal_name
- target_value
- created_at

**Notification**
- notification_id (Primary Key)
- user_id (Foreign Key)
- notification_type
- message
- created_at

### 6. Database Design Considerations
- Use primary keys to uniquely identify records.
- Use foreign keys to establish relationships between tables.
- Apply data validation to maintain accurate information.
- Protect user passwords using secure password hashing.
- Organize data to reduce unnecessary duplication.

### 7. Conclusion
The proposed database design provides a structured way to manage the information required by the Lost Time system. The final database implementation may be adjusted according to the selected backend and database technology.

### 8. Entity Relationship Diagram (ERD)

The ER diagram illustrates the database entities and their relationships.

The system contains five main entities: User, Activity, Task, Goal, and Notification.

A single user can have multiple activities, tasks, goals, and notifications. Each of these records is associated with a user through the `user_id` foreign key.

The diagram represents one-to-many (1:N) relationships between the User entity and the other four entities.
