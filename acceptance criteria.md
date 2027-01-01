US-1:Student Registration
Given the student is on the registration page
when valid details are entered
Then the system should create a new student account
US-2:Student Login
Given the student has a registered account
When correct credentials are entered
Then the student should be logged in successfully
US-3:View Events
Given the students is logged in
When the events page is opened
Then a list of upcoming events should be displayed
US-4:Event Registration
Given the student is logged in
When the student clicks on register for an event
Then the participation should be confirmed
US-5:Add Event
Given the admin is logged in
When event details are submitted
Then the event should be added to the system
US-6:Approve Participation
Given a student has registered for an event
When the admin approves the request
Then the student status should change to approved
