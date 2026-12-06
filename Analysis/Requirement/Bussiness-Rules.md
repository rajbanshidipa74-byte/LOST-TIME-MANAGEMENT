# Business Rules
## Lost Time – Time Management and Productivity Tracking System

### 1. Introduction
This document defines the business rules of the Lost Time system. These rules describe how users manage activities, track time, organize tasks, and analyze productivity.

### 2. Business Rules

#### BR-01: User Account
- Each user must register before accessing protected system features.
- Users must provide valid login credentials.
- Users can access only their own personal information and activity records.

#### BR-02: Activity Tracking
- Users can start tracking an activity.
- Users can stop an active timer.
- The system calculates activity duration based on its start and end times.
- Each completed tracking session should be saved as an activity record.
- A tracking session must have a valid start time and end time.

#### BR-03: Time Calculation
- Activity duration is calculated by subtracting the start time from the end time.
- Total tracked time is calculated by adding the durations of recorded activities.
- The system should avoid counting the same time interval more than once.
- The system should handle incomplete or invalid tracking records appropriately.

#### BR-04: Productivity Classification
- Activities may be classified as productive or unproductive according to their category or user selection.
- Productive time represents time spent on activities that support the user's goals.
- Lost time represents time identified as unproductive according to the system's classification rules.
- Productivity summaries should be based on available activity
