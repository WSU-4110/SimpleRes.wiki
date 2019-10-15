# SPRINT 1

## Sprint 1 planning meeting

### **Goal:**
Create master for repository, implement the log-in feature, set up the user interface, create Java classes for reservations/waitlists and for tables, figure out best database implementation.

### **Estimated man-hours to be spent on sprint 1:** 

8 hours per person, per week * 2 weeks = 16hrs per person

64 total hours

### **Meetings:**

Daily "SCRUM meetings" over chat were held to maintain progress / active communication
In-person meetings:

| Date of Meeting | Attendees | Relevant notes |
| --- | --- | --- |
| 9/25 | Hadi, Michael, Fernando, Bella | Discussed goals, stories for sprint, assigned stories |
| 10/1 | Hadi, Michael, Fernando, Bella | Progress check-in |
| 10/8 | Hadi, Michael, Fernando, Bella | Finalized demo |
| 10/9 | Hadi, Michael, Fernando, Bella | Sprint retrospective meeting |

### **Sprint Retrospective Meeting Notes:**
#### *What we accomplished*
We completed 100% of the tasks and features/stories that we set out to accomplish for this sprint. We felt that we did a great job spreading out the workload between team members, and we kept up great communication between each other.

#### *What we could work on for the next sprint*
For the next sprint, we could make an effort to be more focused on completing code review, and documenting formally on GitHub. For sprint 1, we did not use GitHub's code review feature at all, we did an informal code review/testing process, so for future sprints we will make sure to utilize that feature on GitHub.

### **Stories to be completed:**

Story #1 (Bella): Create master file, basic project template and upload to repository

Story #2 (Hadi): Implement the passcode log-in feature

Story #3 (Michael): User interface - tables

Story #4 (Michael): Table class

Story #5 (Bella): User interface - reservation and waitlist

Story #6 (Fernando): Reservation and waitlist class

Story #7 (Fernando): Research/begin implementing the best implementation for database for this application

### **Breakdown of each story:**

#### **Story #1: Create master file, basic project template and upload to repository**

##### * **Task 1**
Create mock-up of the main user interface  that is accessed after passcode login screen
##### * **Task 2**
Create an android studio project and create initial page that will become the passcode login screen
##### * **Task 3**
Create the second main page that will be accessed after successful passcode login
##### * **Task 4**
Begin implementation of the mock-up of the main user interface by creating the empty nav-bar, side panel for reservation and waitlist, and the area for the table view. Upload to gitHub for team to implement rest of sprint 1 features.

#### **Story #2: Implement the passcode log-in feature**

##### * **Task 1**
Create the Splash Activity that will check if there is a password stored already.
##### * **Task 2**
Create the Create a password page that will let the user create a password.
##### * **Task 3**
Create the Password login page that will let you enter a password to go to the main page.
#### **Story #3: User interface - tables**

##### * **Task 1** 
Create buttons for each table that can be interacted with on the main interface
##### * **Task 2**
Add a popup menu to each button to allow for status changes on each table
##### * **Task 3**
Create the drawable files to set the color of the table based on status chosen

#### **Story #4: Table class**

##### * **Task 1**
Create a class for the tables with the variables for table status, table number and the table name(The group name) and create a constructor for each table 
##### * **Task 2**
implement methods to get and set the different variables of the table class
##### * **Task 3**
Implement the class into the main interface so that it will modify the variables of the table class based on the status chosen


#### **Story #5: User interface - reservation and waitlist**

##### * **Task 1**
Create button in nav bar that will be used to create reservations and waitlist parties, calendar, cover count
##### * **Task 2**
Style side panel, get it set up to work as scrolling list for added reservations and waitlist parties with distinct "waitlist" and "reservation" headers
##### * **Task 3**
Create graphic logo for software for main login page, and to be displayed in nav bar

#### **Story #6: Reservation and waitlist class**

##### * **Task 1**
Create a Waitlist Class
##### * **Task 2**
Implement a format method in order to sort by time
##### * **Task 3**
Implement database (SQLite) entry and retrieval method for class

#### **Story #7: Research/begin implementing the best implementation for database for this application**

##### * **Task 1**
Create an SQLite database to store and sort data from the application
##### * **Task 2**
Create Connection Class with ~~jbdc driver~~ SQLiteDatabase packages


| Team member | Task to be completed | Estimated hours | Actual hours |
| --- | --- | --- | --- |
| Bella | Story 1 - task 1 | 2 hours | 2 hours |
| Bella | Story 1 - task 2 | 3 hours | 3 hours |
| Bella | Story 1 - task 3 | 1 hours | 1 hours |
| Bella | Story 1 - task 4 | 3 hours | 3 hours |
| Bella | Story 5 - task 1 | 3 hours | 3 hours |
| Bella | Story 5 - task 2 | 3 hours | 3 hours |
| Bella | Story 5 - task 3 | 1 hours | 1 hours |
| Michael | Story 3 - task 1 | 2 hours | 2 hours |
| Michael | Story 3 - task 2 | 2 hours | 3 hours |
| Michael | Story 3 - task 3 | 3 hours | 3 hours |
| Michael | Story 4 - task 1 | 1 hours | 1 hours |
| Michael | Story 4 - task 2 | 1 hours | 1 hours |
| Michael | Story 4 - task 3 | 2 hours | 3 hours |
| Fernando | Story 6 - task 1  | 4 hours | 4 hours |
| Fernando | Story 6 - task 2  | 4 hours | 4 hours |
| Fernando | Story 6 - task 3  | 8 hours | 8 hours |
| Fernando | Story 7 - task 1  | 8 hours | 8 hours |
| Fernando | Story 7 - task 2  | 4 hours | 2 hours |
| Hadi | Story 1 - task 1 | 3 hours | 1 hour |
| Hadi | Story 1 - task 2 | 3 hours | 5 hours |
| Hadi | Story 1 - task 3 | 3 hours | 2 hours |