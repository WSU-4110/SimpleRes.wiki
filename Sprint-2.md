# SPRINT 2

## Sprint 2 planning meeting

### **Goal:**
Create pop-up for creating reservation and waitlist parties, <br/>
save user input and create reservation/waitlist "party" and add it to the scrolling list on the sidebar, <br/>
view for scrolling list will show for: <br/> 
reservations: time, party name, # of people, here; <br/> 
waitlist: time (starts at quote and counts down), party name, # of people, text; <br/> 
and a message when empty, <br/>
<br/>
add pop-up when parties are clicked on list to either "seat", "cancel", "view", <br/>
* "seat" party from reservation and waitlist by assigning it to a table (removing them from lists), <br/>
* "cancel" party will remove from list/database without moving to table, <br/>
* "view" party will display information collected for reservation/waitlist - will include "edit" button to change information, 
<br/>
ensure all reservation and waitlist data is stored in local storage, and is saved upon app closure and reopening. <br/>

### **Sprint Retrospective Meeting Notes:**
#### *What we accomplished*
We completed 100% of the tasks and features/stories that we set out to accomplish for this sprint. We felt that we did a great job spreading out the workload between team members, and we kept up great communication between each other.

#### *What we could work on for the next sprint*
For the next sprint, we could make an effort to go over the code with a fine-toothed comb, and be better with testing. 

### **Meetings:**
In-person meetings - Daily " SCRUM meetings" over chat were held to maintain progress / active communication

| Date of Meeting | Attendees | Relevant notes |
| --- | --- | --- |
| 10/9 | Hadi, Michael, Fernando, Bella | Discussed goals for sprint 2, stories for sprint 2, assigned stories to be completed |
| 10/15 | Hadi, Michael, Fernando, Bella | Planned more for sprint 2 and discussed progress |
| 10/23 | Hadi, Michael, Fernando, Bella | Went over more details for sprint 2, adjusted timeline, and discussed progress |
| 10/29 | Hadi, Michael, Fernando, Bella | Had a sprint 2 meeting, went over goals again, discussed progress, set up timeline to establish when stories will be completed |
| 11/5 | Hadi, Michael, Fernando, Bella | Met to discuss sprint 2, begin some planning for sprint 3|

### **Estimated man-hours to be spent on sprint 2:** 

8 hours per person, per week * 2 weeks = 16hrs per person

64 total hours

### **Relevant information:**
Below is a list of assumptions that will be used for the restaurant this application is designed for:
* Restaurant is only open for dinner service, 7 days a week Monday-Sunday
* Business hours are: 4pm-10pm (reservations only allowed until 9pm)
* Restaurant offers reservations every 30 minutes from the start of dinner service to end (4pm-9pm)
* Restaurant allows reservations up to one month in advance
* Restaurant can accommodate parties of size 1-9

### **Stories to be completed:**
Story #1 (Bella): Create a pop-up for creating reservation and waitlist parties

Story #1.5 (Michael): Create date picker for reservation dates in pop-up

Story #2 (Fernando): Take user input and create a reservation or waitlist object  -> get added to list in order according to time for reservations, waitlist according to quote time 

Story #3 (Hadi): Convert sidebar to scrollable container, with the "Reservation" and "Time...party name...etc" and respective waitlist tabs (as shown in mock-up in the product backlog), shows a message when there are none ("No reservations have been made!", "No parties on waitlist at this time!")

Story #4 (Hadi): Add reservation or waitlist clickable-object to scrolling list (they are the same except for time / here vs. text)

Story #5 (Bella): Pop-up menu when parties are clicked -> seat, cancel, view options

Story #6 (Michael): Seat option - assign party to a table from the list / removes from list and database

Story #7 (Fernando): Cancel option - removes the party from list and database

Story #8 (Bella): View option - shows party info with edit button to change the information

Story #9 (Bella): Implement edit button (within view option)

Story #10 (Fernando): Ensure all reservation and waitlist data is stored in local storage and is saved upon app closure and reopening  

Story #10.5 (Michael): Use the saved data from local storage to display the current status of tables after a restart of the app

Story #11 (Bella): Add a refresh button above the reservation and waitlist 

### **Breakdown of each story:**

#### **Story #1: Create pop-up for creating reservation and waitlist parties**
##### * **Task 1**
Create a pop-up when the user selects the existing "Add Party" button within the top-bar of the main interface, asking the user to select if they wish to make a reservation or add a party to the waitlist
##### * **Task 2**
A) If the user selects 'reservation', then a pop-up window will appear where the user enters in the relevant/required information for the reservation:
* Guest name - user enters
* Guest phone number - user enters
* Time of reservation (between 4pm-9pm) - choose from spinner
* [Date of reservation (up to one month in advance) -> [choose from datePicker dialog]
* Party size - user enters
* (Optional) Notes or special requests - user enters

B) Include 'X' button in upper-right corner if user wishes to cancel creating the reservation 

C) Button to 'create reservation' -> [collected information will be stored] and the window will close 

##### * **Task 3**
A) If the user selects 'waitlist', then a pop-up window will appear where the user enters in the relevant/required information for the waitlist addition:
* Guest name - user enters
* Guest phone number - user enters
* Wait time estimate (in minutes) - choose from spinner 
* Party size - user enters
* (Optional) Notes or special requests - user enters

B) Include 'X' button in the upper-right corner if the user wishes to cancel adding someone to the waitlist

C) Button to 'add to waitlist' -> [collected information will be stored] and the window will close  

#### **Story #1.5: Create datePicker for reservation dates in pop-up**
##### * **Task 1**
Show a date picker popup to select a date and update the popup with the date selected. 

#### **Story #2: Take user input and create a reservation or waitlist object  -> get added to list in order according to time for reservations, waitlist according to quote time** 

#### **Story #3: Convert sidebar to scrollable container, with the "Reservation" and "Time...party name...etc" and respective waitlist tabs (as shown in mock-up in the product backlog), shows a message when there are none ("No reservations have been made!", "No parties on waitlist at this time!")**
##### * **Task 1**
Create a party class that gets the information, acts as an Object class.
##### * **Task 2**
Create List Adapters for both Listviews(Reservation and Waitlist)
##### * **Task 3**
Create the Items Layout for both Listviews(Reservation and Waitlist) with a checkbox, time, name, and size.
##### * **Task 4**
Create the ListViews, Connect them with the other components and implement them in the main interface.
##### * **Task 5**
Make the lists display Empty list messages.

#### **Story #4: Add reservation or waitlist clickable-object to scrolling list (they are the same except for time / here vs. text)**
##### * **Task 1**
Make the List Clickable and finalize the lists.

#### **Story #5: Pop-up menu when parties are clicked -> seat, cancel, view options**
##### * **Task 1**
Created menu resource file to store the menu options in.
##### * **Task 2**
Created statement to display the menu when a party is clicked and have the menu appear in that location, handle user input and included space to insert the appropriate intent to begin the corresponding activity for the user's selection.

#### **Story #6: Seat option - assign party to a table from the list / removes from list and database**
##### * **Task 1**
Seating option updates the table buttons name with the party name from the wait list or reservation list removes the party from the list and updates the view.
##### * **Task 2**
Added ability to change the status of the tables to seated and made the tables change color when seated using the wait list and reservation list.

#### **Story #7: Cancel option - removes the party from list and database**

#### **Story #8: View option - shows party info with edit button to change the information**
##### * **Task 1**
When user selects the 'view' option for a reservation or party, a pop-up window almost identical to its respective original creation screen. 
##### * **Task 2**
When the pop-up activity begins, the database ID corresponding to the specific entry will be passed. Creating a link to the database and using the passed ID, the party's information will be populated to the form so that the user can view it 
##### * **Task 3**
Include a close window button in the corner of the pop-up that will close the pop-up and disregard any changes, if any were made, to the party.

#### **Story #9: Implement edit button (within view option)**
##### * **Task 1**
When the user is viewing a party, the form will be populated with all information on the party, and the user will have the option to edit any of these fields
##### * **Task 2**
A 'Save and Exit' button in the lower right corner will save any changes that the user made to the party and record those changes in the database for that party.

#### **Story #10.5: Create datePicker for reservation dates in pop-up**
##### * **Task 1**
Make the data saved in local storage work with the table buttons on the interface.

#### **Story #11: Add a refresh button above the reservation and waitlist**
##### * **Task 1**
Add button in top bar, refresh list data when it is pressed.

### **Adding to backlog for sprint 3**
* Add notes to database
* Validate phone number input to make sure 10 digits entered (currently any amount 1-10 is allowed)
* Get the times to work for viewing parties

### **Bug  S Q U A S H**
* Bug #1 - Empty message list
* Bug #2 - Reservation and waitlist column switch
* Bug #3 - Time cut off for waitlist entries

| Team member | Task to be completed | Estimated hours | Actual hours |
| --- | --- | --- | --- |
| Bella | Story 1 - task 1 | 2 hours | 2 hours |
| Bella | Story 1 - task 2 | 3 hours | 3 hours |
| Bella | Story 1 - task 3 | 3 hours | 3 hours |
| Michael | Story 1.5 - task 1 | 2 hours | 5 hours |
| Fernando | Story 2 | 8 hours | 8 hours |
| Hadi | Story 3 - task 1 | 1.5 hours | 1 hours |
| Hadi | Story 3 - task 2 | 3 hours | 2 hours |
| Hadi | Story 3 - task 3 | 3 hours | 1.5 hours |
| Hadi | Story 3 - task 4 | 2 hours | 4 hours |
| Hadi | Story 3 - task 5 | 1 hours | 2 hours |
| Hadi | Story 4 - task 1 | 2 hours | 2 hours |
| Bella | Story 5 - task 1 | 1 hours | 1 hour |
| Bella | Story 5 - task 2 | 3 hours | 3 hours |
| Michael | Story 6 - task 1 | 3 hours | 4 hours |
| Michael | Story 6 - task 2 | 2 hours | 3 hours |
| Bella | Story 8 - task 1 | 3 hours | 3 hours |
| Bella | Story 8 - task 2 | 2 hours | 2 hours |
| Bella | Story 8 - task 3 | 1 hours | 1 hours |
| Bella | Story 9 - task 1 | 2 hours | 2 hours |
| Bella | Story 9 - task 2 | 2 hours | 2 hours |
| Fernando | Story 10 | 12 hours | 8 hours |
| Michael | Story 10.5 - task 1 | 2 hours | 2 hours |
| Bella | Story 11 - task 1 | 1 hours | 1 hour |
| Bella | Squashed bugs #2, #3 | 1.5 hours | 1.5 hours |

