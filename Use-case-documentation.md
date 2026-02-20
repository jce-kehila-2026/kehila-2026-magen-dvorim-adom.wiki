###USE CASE 1: SUBMIT BEE RESCUE REQUEST

Use Case Name:
Submit Bee Rescue Request

### Brief Description:
A requester submits a new bee rescue case including location, description, and contact details through the system.

### Actors:
Requester

### Preconditions:

The requester has access to the system.

The system is operational.

### Basic Flow:

- The requester navigates to the “Submit Request” page.

- The system displays a rescue request form.

- The requester enters required details (location, description, contact information).

- The requester submits the form.

- The system validates the input.

- The system stores the request in the database.

- The system displays a confirmation message.

- The use case ends successfully.

### Alternate Flow – A1 Missing Required Fields:

The system highlights missing fields and prompts the requester to complete them.

Use case resumes at Basic Flow step 3.

Exception Flow – E1 System Save Failure:

The system displays an error message.

The use case ends.

Post Conditions:

A new rescue case is created and stored in the system.

The case becomes visible to the coordinator