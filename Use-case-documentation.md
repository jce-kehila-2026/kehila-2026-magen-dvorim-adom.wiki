## Magen Dvorim Adom – Use Case Templates

### USE CASE 1: Submit Case Request
### Use Case Name:
 Submit case request

### Brief Description: 
A requester submits a new bee rescue case including location, description, and contact details through the system.

### Actors:
 Requester

### Preconditions:
- The requester has access to the system.
- The system is operational.

### Basic Flow:
1. The requester navigates to the "Submit Request" page.
2. The system displays a rescue request form.
3. The requester enters required details (location, description, contact information).
4. The requester submits the form.
5. The system validates the input.
6. The system stores the request in the database.
7. The system displays a confirmation message: "Your rescue request has been submitted successfully. You will be contacted shortly."
8. The use case ends successfully.

### Alternate Flow:
None.

### Exception Flows:
- E1 – Missing Required Fields
Triggered when the requester submits the form with one or more required fields empty.
1. The system highlights the missing fields in red.
2. The system displays the message: "Please fill in all required fields before submitting."
3. The use case ends.

- E2 – System Save Failure
Triggered when the system cannot save the submitted request to the database.
1. The system displays the message: "An error occurred while saving your request. Please try again later."
2. The use case ends.
Post Conditions:
- A new rescue case is created and stored in the system.
- The case becomes visible to the coordinator.

### USE CASE 2: Assign Volunteer to Case
### Use Case Name:
 Assign volunteer to case

### Brief Description:
 The coordinator assigns an available volunteer to a bee rescue case.

### Actors: 
Coordinator

### Preconditions:
- The coordinator is logged in.
- There is at least one unassigned rescue case.
- Volunteers exist in the system.

### Basic Flow:
1. The coordinator accesses the case management section.
2. The system displays a list of pending cases.
3. The coordinator selects a case.
4. The system displays available volunteers.
5. The coordinator selects a volunteer.
6. The system assigns the volunteer to the case.
7. The system sends a notification to the volunteer.
8. The use case ends successfully.

### Alternate Flow:
None.

### Exception Flows:
- E1 – No Available Volunteers
Triggered when all volunteers are currently assigned or unavailable.
1. The system displays the message: "No volunteers are currently available. Please try again later or contact volunteers directly."
2. The use case ends.

- E2 – Assignment Save Failure
Triggered when the system fails to save the volunteer assignment.
1. The system displays the message: "An error occurred while assigning the volunteer. Please try again."
2. The use case ends.
Post Conditions:
- The case is assigned to a volunteer.
- The assignment is recorded in the system.
- The volunteer receives a notification.

### USE CASE 3: Update Case Status
### Use Case Name:
 Update case status

### Brief Description: 
The volunteer updates the rescue case status during or after handling the case.

### Actors: 
Volunteer

### Preconditions:
- The volunteer is logged in.
- The case is assigned to the volunteer.

### Basic Flow:
1. The volunteer accesses assigned cases.
2. The system displays the case details.
3. The volunteer selects "Update Status."
4. The volunteer selects a status (In Progress / Completed / Cancelled).
5. The volunteer optionally adds notes or photos.
6. The system saves the update.
7. The system notifies the coordinator.
8. The use case ends successfully.

### Alternate Flow:
- A1 – Volunteer Cancels Update
Triggered if the volunteer decides not to proceed with the status update.
1. The volunteer selects "Cancel."
2. The system discards any unsaved changes and returns to the case details view.
3. The use case ends.

### Exception Flows:
- E1 – Save Failure
Triggered when the system cannot save the status update.
1. The system displays the message: "An error occurred while saving the status update. Please try again."
2. The use case ends.
Post Conditions:
- The case status is updated in the system.
- The coordinator is informed.

### USE CASE 4: Track Case Progress
###Use Case Name:
 Track Case Progress
### Brief Description:
 The coordinator monitors the progress of all active rescue cases.

### Actors: 
Coordinator

### Preconditions:
- The coordinator is logged in.
- Rescue cases exist in the system.

### Basic Flow:
1. The coordinator accesses the dashboard.
2. The system displays all active cases.
3. The coordinator views case status and assigned volunteer.
4. The coordinator filters cases by status or location.
5. The use case ends successfully.

### Alternate Flow:
- A1 – No Active Cases
Triggered when there are no active cases in the system at the time of access.
1. The system displays the message: "No active cases found."
2. The use case ends.

### Exception Flows:
- E1 – Data Load Failure
Triggered when the system fails to retrieve case data from the database.
1. The system displays the message: "Unable to load case data. Please refresh the page or try again later."
2. The use case ends.
Post Conditions:
- The coordinator has an updated overview of case progress.

### USE CASE 5: Send Notification
### Use Case Name: 
Send Notification

### Brief Description:
The system sends automatic notifications when a case is assigned or updated. This use case is triggered by "Assign Volunteer to Case" and "Update Case Status."

### Actors: 
System

### Preconditions:
- A case assignment or status update event occurs.
- The user has valid contact information.

### Basic Flow:
1. A triggering event occurs (assignment or status update).
2. The system generates a notification message.
3. The system sends the notification via email or app.
4. The system logs the notification.
5. The use case ends successfully.

### Alternate Flow:
- A1 – Notifications Disabled
Triggered when the user has disabled notifications in their settings.
1. The system skips sending the notification.
2. The system logs the event without sending.
3. The use case ends.

### Exception Flows:
- E1 – Notification Sending Failure
Triggered when the system cannot deliver the notification.
1. The system logs the failure with a timestamp and reason.
2. The system displays the internal log message: "Notification delivery failed for [User]. Retrying according to retry policy."
3. The system may retry according to policy.
4. The use case ends.

### Post Conditions:
- The relevant user is notified (if enabled).
- Notification activity is recorded in the system.

