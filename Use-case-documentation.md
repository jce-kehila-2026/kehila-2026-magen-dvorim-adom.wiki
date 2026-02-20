# Use Case 1: Submit Bee Rescue Request# Submit Bee Rescue Request
## Use Case Name:
•Submit Bee Rescue Request

## Brief Description:
A requester submits a new bee rescue case including location, description, and contact details through the system.
## Actors:
Requester
## Preconditions:
   •The requester has access to the system.
   •The system is operational.
## Basic Flow:
    1.The requester navigates to the “Submit Request” page.
    2.The system displays a rescue request form.
    3.The requester enters required details (location, description, contact information).
    4.The requester submits the form.
    5.The system validates the input.
    6.The system stores the request in the database.
    7.The system displays a confirmation message.
    8.The use case ends successfully.
## Alternate Flow:
### A1 – Missing Required Fields:
       • The system highlights missing fields and prompts the requester to complete them.
       • Use case resumes at Basic Flow step 3.
## Exception Flow:
###E1 – System Save Failure
       • The system displays an error message.
       • The use case ends.
## Post Conditions:
       • A new rescue case is created and stored in the system.
       • The case becomes visible to the coordinator.

 # Use Case 2: Assign Volunteer to Case
## Use Case Name:
•Assign Volunteer to Case

## Brief Description:
The coordinator assigns an available volunteer to a bee rescue case.
## Actors:
Coordinator
## Preconditions:
       • The coordinator is logged in.
       • There is at least one unassigned rescue case.
       • Volunteers exist in the system.
## Basic Flow:
    1.The coordinator accesses the case management section.
    2.The system displays a list of pending cases.
    3.The coordinator selects a case.
    4.The system displays available volunteers.
    5.The coordinator selects a volunteer.
    6.The system assigns the volunteer to the case.
    7.The system sends a notification to the volunteer.
    8.The use case ends successfully.
## Alternate Flow:
###A1 – Selected Volunteer Unavailable
     • The system displays a warning.
     • The system shows alternative available volunteers.
     • Use case resumes at Basic Flow step 5.
## Exception Flow:
###E1 – Assignment Save Failure
     • The system displays an error message.
     • The use case ends.
## Post Conditions:
     • The case is assigned to a volunteer.
     • The assignment is recorded in the system.
     • The volunteer receives notification.


#Use Case 3: Update Case Status
## Use Case Name:
• Update Case Status

##  Brief Description:
The volunteer updates the rescue case status during or after handling the case.
## Actors:
Volunteer
## Preconditions:
     • The volunteer is logged in.
     • The case is assigned to the volunteer.
## Basic Flow:
    1. The volunteer accesses assigned cases.
    2.The system displays case details.
    3.The volunteer selects “Update Status.”
    4.The volunteer selects a status (In Progress / Completed / Cancelled).
    5.The volunteer optionally adds notes or photos.
    6.The system saves the update.
    7.The system notifies the coordinator.
    8.The use case ends successfully.
## Alternate Flow:
###A1 – No Status Change
      • The volunteer cancels the update.
      • The use case ends.
## Exception Flow:
###E1 – Save Failure
      • The system displays an error message.
      • The use case ends.
## Post Conditions:
      • The case status is updated in the system.
      • The coordinator is informed.

#Use Case 4: Track Case Progress
## Use Case Name:
•Track Case Progress

## Brief Description:
The coordinator monitors the progress of all active rescue cases.
## Actors:
Coordinator
## Preconditions:
     • The coordinator is logged in.
     • Rescue cases exist in the system.
## Basic Flow:
    1. The coordinator accesses the dashboard.
    2. The system displays all active cases.
    3. The coordinator views case status and assigned volunteer.
    4. The coordinator filters cases by status or location.
    5. The use case ends successfully.
## Alternate Flow:
### A1 – No Active Cases
      • The system displays a message: “No active cases.”
      • The use case ends.
## Exception Flow:
### E1 – Data Load Failure
      • The system displays an error message.
      • The use case ends.
## Post Conditions:
The coordinator has an updated overview of case progress.

# Use Case 5: Send Notification (Triggered Use Case)
## Use Case Name:
• Send Notification

## Brief Description:
The system sends automatic notifications when a case is assigned or updated.
This use case is triggered by other use cases such as “Assign Volunteer to Case” and “Update Case Status.”
## Actors:
System
## Preconditions:
      • A case assignment or status update event occurs.
      • The user has valid contact information.
## Basic Flow:
  1. A triggering event occurs (assignment or update).
  2. The system generates a notification message.
  3. The system sends the notification via email or app.
  4. The system logs the notification.
  5. The use case ends successfully.
## Alternate Flow:
### A1 – Notifications Disabled
    • The system logs the event without sending notification.
    • The use case ends.
## Exception Flow:
### E1 – Notification Sending Failure
    • The system logs the failure.
    • The system may retry according to policy.
    • The use case ends.
## Post Conditions:
    • The relevant user is notified (if enabled).
    • Notification activity is recorded in the system.


