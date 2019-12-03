# SPRINT 3

## Sprint 3 planning meeting

### **Goals:**
* Need to add waitlist notes to the database so they can be stored and then viewed and edited later
* Keep track of completed covers -> Need to be stored for each date
* Texting feature for waitlist parties -> We will also need the check marks for when a waitlist party is texted and the check marks for when a reservation is checked in to persist upon app closer -> Validate phone number input to make sure 10 digits entered (currently any amount 1-10 is allowed)
* Get the times to work for viewing parties / reservations (?? What do we still need)
* Validate input for when info is changed on the view/edit pop-up window
* Clean up seating option by creating an 'escape' button
* Need a better way to refresh the list as parties are added to it (so like, not the refresh button)
* Need to implement the calendar feature for viewing future and past dates
1. Date picker when the calendar icon is clicked
2. If the date selected is a PAST date 
<br/>- then display a popup that shows the date that has been selected and the covers that were completed for that date
3. If the date selected is a FUTURE date
<br/>- then display a popup for that date that displays the date selected, as well as a list view that is identical to the party list view on the main interface screen showing any reservations or waitlist parties that have been added for the selected date
<br/>- user can select a party to the view/edit pop-up activity, it works the same by passing dbID, etc.
* Keep track of completed covers for current shift and display accurate count as tables are seated
* Make an option to seat a walk-in party without adding to the list
* Make checkboxes not clickable, but changeable by using the menu option 
* Need to add necessary documentation to GitHub page: readme.md and installation.md
* Cosmetic touch-ups / changing colors / polishing UI
* Code touch-ups / refactoring codebase / organizing files better

### **Meetings:**
In-person meetings - Daily " SCRUM meetings" over chat were held to maintain progress / active communication

| Date of Meeting | Attendees | Relevant notes |
| --- | --- | --- |
| 11/7 | Hadi, Michael, Fernando, Bella | Discussed goals for sprint 3, stories for sprint 3, assigned stories to be completed |
| 11/14 | Hadi, Michael, Fernando, Bella | Checked in about sprint 3 progress, updated stories for calendar feature |
| 11/21 | Hadi, Michael, Fernando, Bella | Checked in about sprint 3 progress, added new stories to be completed |
| 11/26 | Hadi, Michael, Fernando, Bella | Checked in about sprint 3 progress, finalized stories |

### **Estimated man-hours to be spent on sprint 2:** 

8 hours per person, per week * 2 weeks = 16hrs per person

64 total hours

### **Stories to be completed:**
Story #1 (Fernando): Add waitlist notes to the database so they can be stored and then viewed and edited later, and keep track of completed covers

Story #2 (Hadi): Texting feature for waitlist parties

Story #3 (Fernando): Get the times to work for viewing parties

Story #4 (Bella): Validate input for when info is changed on the view/edit pop-up window

Story #5 (Michael): Clean up seating option by creating an 'escape' button

Story #6 (Michael): Need a better way to refresh the list

-- BEGIN calendar feature stories <br/>
Story #7 (Michael): Create DatePicker pop-up when the user selects the calendar button in the top bar
* Save the date selected as a string (Fernando, what is the best format to store it in for the DB???)

Story #8 (Bella): Create empty pop-up templates for when when user selects PAST or FUTURE date
* Will include dummy fields to be filled in by stories 10, 11, 12
* Populate the pop-up displayDate fields with selected date that was passed to the activity

Story #9 (Michael): Check to see which date is selected (Past or Future), and call proper pop-up

Story #10 (Michael): Fill PAST pop-up template
* PAST:
<br/>- If cover count information, display it 
<br/>- Otherwise, display message saying "No information available for this date"

Story #11 (Hadi): Fill FUTURE pop-up template
* FUTURE:
<br/>- Show scrollable ListView (similar to MainInterface one), except only for reservations
<br/>- When list item is clicked, user can choose to VIEW/EDIT or CANCEL the party (similar to Main Interface)

Story #12 (Fernando): Use pull information for selected date from database to populate list 
* FUTURE:
<br/>- Pull reservations and populate the list (display empty list if none have been made
* PAST:
<br/>- Pull cover count information (display none available message if none)
* Make sure that database is storing the cover count (by number of people in each party, not by number of tables)
* Make sure that database can store the "check-mark status" for each party (will be used to checking the party in for reservations and for texting the waitlist parties).

-- END calendar feature stories

Story #13 (Bella): Create pop-up for seating a walk-in party

Story #14 (Michael): Complete seating feature for a walk-in party

Story #15 (Bella): Change menu options for reservation and waitlist parties

-- Last week

(Fernando finishes populating past/future pop-ups)

Story #16 : Display completed covers in lower right corner 
- Starts at 0 for day, updates with each reservation/wait-list/walk-in party that is sat at a table
- Cover count is stored in database for that day

Story #17 (Bella): Checkboxes are not clickable and only change when user hits 'here' or 'text' on the dropdown menu

Story #18 (Hadi): Add documentation to GitHub page (readme.md & Installation.md)

Story #19 (Michael): Make a toast when text button is here that says 'Texted {party name}' 
 
### **Breakdown of stories (if necessary):**
#### **Story #1: Add waitlist notes to the database so they can be stored and then viewed and edited later, and keep track of completed covers**
##### * **Task 1**
change database interface to take additional values for the new column
##### * **Task 2**
change the code in the activities to account for the notes
#### **Story #2: Texting feature for waitlist parties**
##### * **Task 1**
Set an onClicklistener when choose text.
##### * **Task 2**
Text the predefined message to the number of the selected party.
#### **Story #4: Validate input for when info is changed on the view/edit pop-up window**
##### * **Task 1**
change functions in the create reservation and waitlist party pop-ups to validate the phone number input
##### * **Task 2**
add functions in the view reservation and waitlist party pop-ups to actually validate the input when a user opts to save changes that they have made
##### * **Task 3**
add toasts that prompt the user to enter any missing information for both reservation & waitlist create & view activities
##### * **Task 4**
remove refresh list button, as it is not needed any longer

#### **Story #5: Clean up seating option by creating an 'escape' button**
##### * **Task 1**
create a button to cancel the seating option, by default it is invisible and you cant interact with it, once the seating option is selected from the lists or as a walkin party the button becomes visible. If the button is selected the app will stop listening for clicks on the tables and the seating task is cancelled. 

#### **Story #6: Need a better way to refresh the list**
##### * **Task 1**
Change the code to start the activities to listen for their completion, once they complete, the code to refresh lists on the main interface is called.
##### * **Task 2**
Add code in each activity that the listener is attached to that will respond with the correct code to inform the main activity what to do.

#### **Story #7: Create DatePicker pop-up when the user selects the calendar button in the top bar**
##### * **Task 1**
Implement the datepicker into the main activity to open once the button is selected, store the selected date as a string thats formatted for use in the database, it is also used for the past and future popup

#### **Story #8: Create empty pop-up templates for when when user selects PAST or FUTURE date**
##### * **Task 1**
Create two new blank activities, one for viewing past dates and one for viewing future dates. Style each pop-up with empty fields to display the necessary information. The future pop-up will display the date selected and contain a scrollable list for the user to view reservations that have been made for that date, if any. the past pop-up will display the date selected and the amount of covers that were completed for that date, if any.
##### * **Task 2**
Add code/comments on each pop-up to indicate where/what information will need to be pulled from the database to be displayed on each pop-up. Add code/comments to the Main Interface activity that will call each activity depending on which date the user selects from the calendar.
##### * **Task 3**
Write methods to parse through the dateSelected that is passed to the activity and return the date as string values to display in the pop-up.

#### **Story #9: Check to see which date is selected (Past or Future), and call proper pop-up**
##### * **Task 1**
implement an onDismiss listener in the main activity and add to the datepicker dialog code to send the information back to the main activity. Also added a way to differentiate between when you want to use the method in the ondismiss, since the other datepicker does not need to do this activity.
##### * **Task 2**
after the date picker at the top dismisses the appropriate popup will show up based on the date selected using the onDismiss listener, if it is the same as the current day it will inform the user with a toast saying "Current Day".

#### **Story #11: Future Pop-up**
##### * **Task 1**
Create a Scrollable ListView for the Future pop-up.
##### * **Task 2**
Create a Menu on Click for options View and Cancel.
#### **Story #13: Create pop-up for seating a walk-in party**
##### * **Task 1**
Create a new menu option when the user taps the 'create new' button that gives the option to create a new walk-in party. Create and style a new pop-up window that is called when the user selects the 'walk-in' option that will prompt the user to enter the number of people in the party, or cancel the activity.

#### Story #14: Complete seating feature for a walk-in party**
##### * **Task 1**
after the popup is called a listener is created to look for which table is selected and will change the status to seated. 
##### * **Task 2**
Add the selected amount of people to the cover 

#### Story #15: Change menu options for reservation and waitlist parties**
##### * **Task 1**
Create two new menu resource files, adding 'Here' option for reservations and 'Text' option for waitlist parties. In the main interface change the menu called for reservations to the new reservation one and do the same thing for the waitlist parties. Add to reservation switch statement an option for 'Here' and add to the waitlist switch statement an option for 'Text'
#### **Story #18: Add documentation to Github**
##### * **Task 1**
Create the ReadMe.md, Installation.md and License.md files
### **Bug  S Q U A S H**
* Keep track of any bugs here

| Team member | Task to be completed | Estimated hours | Actual hours |
| --- | --- | --- | --- |
| Fernando | Story 1 - Task 1 | 8 | 4 |
| Fernando | Story 1 - Task 2 | 8 | 4 |
| Hadi | Story 2 | 8 | 8 |
| Fernando | Story 3 | 1 | 1 |
| Bella | Story 4 - Task 1 | 2 | 2 |
| Bella | Story 4 - Task 2 | 2 | 2 |
| Bella | Story 4 - Task 3 | 2 | 2 |
| Bella | Story 4 - Task 4 | .5 | .5 |
| Michael | Story 5 - Task 1| 2 | 2 |
| Michael | Story 6 - Task 1| 3 | 3 | 
| Michael | Story 6 - Task 2| 1 | 1 |
| Michael | Story 7 - Task 1| 2 | 2 |
| Bella | Story 8 - Task 1 | 3 | 3 |
| Bella | Story 8 - Task 2 | 2 | 2 |
| Michael | Story 9 - Task 1| 3 | 3 |
| Michael | Story 9 - Task 2| 2 | 2 |
| Michael | Story 10 - Task 1| 1 |1 |
| Hadi | Story 11 | 5 | 3 |
| Fernando | Story 12 | 8 | 8 |
| Bella | Story 13 - Task 1 | 2 | 2 |
| Michael | Story 14 - Task 1| 2 | 2 |
| Bella | Story 15 - Task 1 | 1 | 1 |
| Fernando | Story 16 | 5 | 5 |
| Bella | Story 17 | 2 | 2 |
| Hadi | Story 18 | 2 | 3 |
| Michael | Story 19 | 1 | 1 |
| Bella | Refactoring | 4 | 4 |