## Magen Dvorim Adom – Use Case Templates

### USE CASE 1: Submit Case Request
### Use Case Name:
 Submit case request

### Brief Description: 
A requester submits a new bee rescue case including location, description, and contact details.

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
7. The system displays a confirmation message: "Your rescue request has been submitted successfully."
8. The use case ends successfully.


### Alternate Flow:
None.

### Exception Flows:
**E1 – Missing Required Fields**
- Triggered when the requester submits the form with one or more required fields empty.
- The system highlights the missing fields in red.
- The system displays the message: "Please fill in all required fields before submitting."
- The use case ends.

**E2 – System Save Failure**
- Triggered when the system cannot save the submitted request to the database.
- The system displays the message: "An error occurred while saving your request. Please try again later."
- The use case ends.

### Post Conditions:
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
**E1 – No Available Volunteers**
- Triggered when all volunteers are currently assigned or unavailable.
- The system displays the message: "No volunteers are currently available. Please try again later or contact volunteers directly."
- The use case ends.

**E2 – Assignment Save Failure**
- Triggered when the system fails to save the volunteer assignment.
- The system displays the message: "An error occurred while assigning the volunteer. Please try again."
- The use case ends.

### Post Conditions:
- The case is assigned to a volunteer.
- The assignment is recorded in the system.
- The volunteer receives a notification.



### USE CASE 3: View Assigned Case
### Use Case Name:
View assigned case

### Brief Description:
The volunteer views details of the rescue cases assigned to them.
### Actors:
Volunteer

### Preconditions:
- The volunteer is logged in.
- At least one case is assigned to the volunteer.

### Basic Flow:
1. The volunteer navigates to "My Cases."
2. The system displays a list of assigned cases.
3. The volunteer selects a case.
4. The system displays full case details (location, requester info, notes, status).
5. The use case ends successfully.

### Exception Flows:
**E1 – No Assigned Cases**
- The system displays:"You have no assigned cases at the moment."
- The use case ends.
** E2 – Data Load Failure**
- The system displays:"Unable to load case details. Please try again later."
- The use case ends.

### Post Conditions:
• The volunteer views the case details.



### USE CASE 4: Manage Cases
### Use Case Name:
Manage cases

### Brief Description:
The coordinator or admin manages all rescue cases, including viewing, filtering, and updating administrative information.

### Actors:
Admin

### Preconditions:
- The user is logged in with coordinator/admin privileges.
- Cases exist in the system.
### Basic Flow:
1. The coordinator accesses the case management dashboard.
2. The system displays all cases (active, pending, completed).
3. The coordinator filters or searches cases.
4. The coordinator views case details.
5. The coordinator performs management actions (e.g., reassign, archive, update notes).
6. The system saves the changes.
7. The use case ends successfully.

### Exception Flows:
**E1 – Data Load Failure**
- The system displays:"Unable to load case data. Please try again later."
- The use case ends.

**E2 – Save Failure**
- The system displays:"An error occurred while saving changes. Please retry."
- The use case ends

### Post Conditions:
• Case information is updated.
• Changes are stored in the system.



### USE CASE 5: View Case History
### Use Case Name:
View case history

### Brief Description:
The coordinator or admin views the full history of a rescue case, including updates, volunteer assignments, and status changes.

### Actors:
Coordinator

### Preconditions:
- The user is logged in with coordinator/admin privileges.
- The selected case exists in the system.

### Basic Flow:
1. The coordinator selects a case from the case management dashboard.
2. The system displays the case details.
3. The coordinator selects "View History."
4. The system displays a chronological list of all updates, assignments, and status changes.
5. The use case ends successfully.

### Exception Flows:
**E1 – No History Available**
- The system displays: "No history is available for this case."
- The use case ends.

**E2 – Data Retrieval Failure**
- The system displays: "Unable to load case history. Please try again later."
- The use case ends.

### Post Conditions:
• The coordinator views the full history of the case.

Here is the UML:
[Final_UML.pdf](https://github.com/user-attachments/files/26064340/Final_UML.pdf)
<img width="1785" height="1818" alt="image" src="https://github.com/user-attachments/assets/3a66d6ec-6619-4110-a704-6d4b6e87c89c" />


[use case- diagram (1).pdf](https://github.com/user-attachments/files/26868372/use.case-.diagram.1.pdf)
<img width="1438" height="1311" alt="image" src="https://github.com/user-attachments/assets/60456d46-41e5-4eac-a079-2f77ed69e5ff" />

