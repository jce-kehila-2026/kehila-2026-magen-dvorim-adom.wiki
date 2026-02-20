### USE CASE 1: SUBMIT BEE RESCUE REQUEST

### Use Case Name:
Submit Bee Rescue Request

### Brief Description:
A requester submits a new bee rescue case including location, description, and contact details through the system.

### Actors:
Requester

### Preconditions:

The requester has access to the system.

The system is operational.

### Basic Flow:

The requester navigates to the “Submit Request” page.

The system displays a rescue request form.

The requester enters required details (location, description, contact information).

The requester submits the form.

The system validates the input.

The system stores the request in the database.

The system displays a confirmation message.

The use case ends successfully.

### Alternate Flow:
A1 – Missing Required Fields

The system highlights missing fields and prompts the requester to complete them.

Use case resumes at Basic Flow step 3.

### Exception Flow:
E1 – System Save Failure

The system displays an error message.

The use case ends.

### Post Conditions:

A new rescue case is created and stored in the system.

The case becomes visible to the coordinator.

### USE CASE 2: ASSIGN VOLUNTEER TO CASE

### Use Case Name:
Assign Volunteer to Case

### Brief Description:
The coordinator assigns an available volunteer to a bee rescue case.

### Actors:
Coordinator

### Preconditions:

The coordinator is logged in.

There is at least one unassigned rescue case.

Volunteers exist in the system.

### Basic Flow:

The coordinator accesses the case management section.

The system displays a list of pending cases.

The coordinator selects a case.

The system displays available volunteers.

The coordinator selects a volunteer.

The system assigns the volunteer to the case.

The system sends a notification to the volunteer.

The use case ends successfully.

### Alternate Flow:
A1 – Selected Volunteer Unavailable

The system displays a warning.

The system shows alternative available volunteers.

Use case resumes at Basic Flow step 5.

### Exception Flow:
E1 – Assignment Save Failure

The system displays an error message.

The use case ends.

### Post Conditions:

The case is assigned to a volunteer.

The assignment is recorded in the system.

The volunteer receives notification.

### USE CASE 3: UPDATE CASE STATUS

### Use Case Name:
Update Case Status

### Brief Description:
The volunteer updates the rescue case status during or after handling the case.

### Actors:
Volunteer

### Preconditions:

The volunteer is logged in.

The case is assigned to the volunteer.

### Basic Flow:

The volunteer accesses assigned cases.

The system displays case details.

The volunteer selects “Update Status.”

The volunteer selects a status (In Progress / Completed / Cancelled).

The volunteer optionally adds notes or photos.

The system saves the update.

The system notifies the coordinator.

The use case ends successfully.

### Alternate Flow:
A1 – No Status Change

The volunteer cancels the update.

The use case ends.

### Exception Flow:
E1 – Save Failure

The system displays an error message.

The use case ends.

### Post Conditions:

The case status is updated in the system.

The coordinator is informed.

### USE CASE 4: TRACK CASE PROGRESS

### Use Case Name:
Track Case Progress

### Brief Description:
The coordinator monitors the progress of all active rescue cases.

### Actors:
Coordinator

### Preconditions:

The coordinator is logged in.

Rescue cases exist in the system.

### Basic Flow:

The coordinator accesses the dashboard.

The system displays all active cases.

The coordinator views case status and assigned volunteer.

The coordinator filters cases by status or location.

The use case ends successfully.

### Alternate Flow:
A1 – No Active Cases

The system displays a message: “No active cases.”

The use case ends.

### Exception Flow:
E1 – Data Load Failure

The system displays an error message.

The use case ends.

### Post Conditions:

The coordinator has an updated overview of case progress.

### USE CASE 5: SEND NOTIFICATION (TRIGGERED USE CASE)

### Use Case Name:
Send Notification

### Brief Description:
The system sends automatic notifications when a case is assigned or updated.
This use case is triggered by other use cases such as “Assign Volunteer to Case” and “Update Case Status.”

### Actors:
System

### Preconditions:

A case assignment or status update event occurs.

The user has valid contact information.

### Basic Flow:

A triggering event occurs (assignment or update).

The system generates a notification message.

The system sends the notification via email or app.

The system logs the notification.

The use case ends successfully.

### Alternate Flow:
A1 – Notifications Disabled

The system logs the event without sending notification.

The use case ends.

### Exception Flow:
E1 – Notification Sending Failure

The system logs the failure.

The system may retry according to policy.

The use case ends.

### 
![Magen Dvorim Adom Final use case diagram](https://github.com/user-attachments/assets/21359315-6a6d-4930-b580-f64595dfc3f7)
![Magen Dvorim Adom Final use case diagram](https://github.com/user-attachments/assets/21359315-6a6d-4930-b580-f64595dfc3f7)
![Magen Dvorim Adom Final use case diagram](https://github.com/user-attachments/assets/a009d7ea-cac4-40b1-834d-5a409f442d60)
![Magen Dvorim Adom Final use case diagram](https://github.com/user-attachments/assets/a009d7ea-cac4-40b1-834d-5a409f442d60)
![Screenshot_15-2-2026_0311_](https://github.com/user-attachments/assets/66b08225-0e34-48c1-b032-48f49ed30827)
![Screenshot_15-2-2026_0311_](https://github.com/user-attachments/assets/66b08225-0e34-48c1-b032-48f49ed30827)
### Post Conditions:

The relevant user is notified (if enabled).

Notification activity is recorded in the system.