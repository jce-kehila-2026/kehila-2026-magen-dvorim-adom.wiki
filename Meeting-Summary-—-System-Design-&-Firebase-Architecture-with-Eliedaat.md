**1. Main Goal of the Meeting**

The discussion focused on:

Designing the system architecture correctly
Building the database using Firebase / NoSQL
Organizing collections and documents
Planning for future scalability
Keeping the MVP simple
Managing statuses, results, history, and users
Firebase Authentication
Performance, cost, and security considerations

**2. General Technical Direction**

It was agreed that:

Firebase + NoSQL is highly suitable for the project.
There is currently no need for a complex SQL database.
The current priority is:
Building a simple MVP
Maintaining a clean architecture
Keeping the system scalable for future expansion

**3. Most Important Rule: Consistency**

A strong emphasis was placed on:

Consistent collection names
Consistent field names
Following a single naming convention throughout the project

Example:

users
cases
appParams

Instead of:

Users
Cases
userTable

Because Firebase treats:

Cases
cases

as two completely different collections.

**4. Firebase NoSQL Design Philosophy**

In NoSQL:

Documents should preferably be “fat.”
Reducing the number of requests is very important.

Example:
If data must be fetched from:

cases
users
volunteers

→ that means 3 requests.

Instead, important related data can sometimes be stored inside the same document to reduce reads.

**5. Firebase Cost Model**

Firebase charges not only for:

storage size

but also for:

reads
writes
requests
uploads/downloads

Therefore:

Excessive requests may increase costs.
Bots or heavy usage can cause problems.
The system may become slow or unstable under heavy load.

**6. Security Considerations**

It was mentioned that:

Any public-facing functionality may become vulnerable to bots or abuse.
In the future, the system may require:
rate limiting
CAPTCHA
Firebase Rules
request validation

However:

This is not currently a priority for the MVP.

**7. Suggested Core Collections**
users
users/{uid}

Stores:

name
email
role
phone
etc.
cases
cases/{caseId}

Stores:

requester data
status
result
coordinatorId
assigned volunteer
images
timestamps
appParams / reference tables

Stores:

status values
result values
dropdown values
configurable options

**8. Status vs Result vs History**
Status

Represents the current state of the case:

open
assigned
in_progress
closed
Result

Represents the final outcome:

completed
cancelled
duplicate
no_treatment
Case History

Stores:

all status changes over time
timestamps
audit trail

The organization owner currently does not consider it necessary, but it was emphasized that:

history is extremely valuable for analytics
reporting
donors
investors
future AI capabilities

**9. Reference Tables / App Parameters**

Two approaches were suggested:

Option 1 — Firebase-based Dynamic Parameters

Using collections such as:

appParams/statusValues
appParams/resultValues
Option 2 — Constants Inside the Code

Using a simple:

const.js

Example:

export const params = {
  statusValues: [...],
  resultValues: [...]
}

This is the simpler approach for the current stage.


**10. Current Recommendation**

Start with:

simple constants
scalable architecture

Then later:

migrate to Firebase dynamic parameters if needed.

**11. Dropdown Philosophy**

Every dropdown should use:

centralized predefined values

instead of allowing users to type arbitrary values manually.

Goals:

consistency
avoiding duplicates
easier maintenance

**12. Users & Authentication**
Firebase Authentication

The system currently uses:

Google Login
Email/Password Login

Firebase provides:

currentUser.uid
Users Collection

A collection should exist:

users/{firebaseUID}

using the same UID provided by Firebase Authentication.

**13. Authentication Flow**

After login:

Firebase authenticates the user
The user becomes the authenticated current user
The application retrieves:
user.uid
The app reads:
users/{uid}
Then retrieves:
role
permissions
profile information

**14. Friends / Mailing List**

It was clarified that:

Friends are not volunteers.
They are more like:
supporters
donors
mailing list contacts

Therefore:

they do not need login access
they should not self-register
only admins can add them

**15. Images & Future AI Potential**

Images may become extremely valuable in the future.

Possible future capabilities:

AI image analysis
bee type detection
risk estimation
analytics
scientific insights

However:

images increase storage costs
not every case requires images

**16. Statistics Dashboard**

It was suggested to build:

An Admin Statistics Screen

Including:

number of handled cases
number of volunteers
growth over time
analytics graphs

Even if the client does not currently require it.

**17. Flexible / Data-Driven Architecture**

A more advanced concept was discussed:

dynamic forms
configurable parameters
form generators

Where:

the database itself influences how the UI is generated.

This was described as a more advanced architectural level.

**18. Frontend Structure**

The current project structure is:

frontend only
no separate backend server
Firebase acts as the backend service

It was confirmed that:

the project is running properly
the VS Code setup is good
the structure is generally well organized
19. Git / Team Collaboration

If major structural changes are made:

the rest of the team must pull the new changes from GitHub
coordination is important before deleting or heavily modifying folders

**20. Final Recommendations**
Current Priorities:

✅ Keep the MVP simple
✅ Use Firebase NoSQL
✅ Create a users collection
✅ Use Firebase Authentication
✅ Centralize status/result values
✅ Maintain naming consistency
✅ Keep the architecture scalable
✅ Avoid over-engineering
✅ Think about future analytics and AI integration
✅ Build with future flexibility in mind

Suggested Initial Structure
users/
cases/
appParams/
friends/
Suggested appParams
statusValues
resultValues
volunteerLevels
skills
daysOfWeek
General Philosophy

Build the simplest working version now,
while designing the system in a way that allows future scalability, analytics, AI integration, and dynamic configuration later.


**The following topics are important for us to learn from the React video series that was shared:**

- Form
- Menu
- Table
- Button
- Navigation (Nav)
- Router


**Meeting Mentor / Instructor:**
elidaatad@post.jce.ac.il


<img width="1200" height="1600" alt="WhatsApp Image 2026-05-18 at 08 50 56 (5)" src="https://github.com/user-attachments/assets/046156ad-6456-4c68-89e1-c3c19b170b47" />
<img width="1200" height="1600" alt="WhatsApp Image 2026-05-18 at 08 50 56 (4)" src="https://github.com/user-attachments/assets/c846dfcf-8bcf-492e-befa-ac99dcd97dac" />
<img width="1200" height="1600" alt="WhatsApp Image 2026-05-18 at 08 50 56 (3)" src="https://github.com/user-attachments/assets/b65987a3-3322-45b6-a73b-f5c808a1f0ff" />
<img width="1200" height="1600" alt="WhatsApp Image 2026-05-18 at 08 50 56 (2)" src="https://github.com/user-attachments/assets/0107df0b-1706-4294-afd1-a22c5c19af82" />
<img width="1200" height="1600" alt="WhatsApp Image 2026-05-18 at 08 50 56 (1)" src="https://github.com/user-attachments/assets/027d1de2-8a50-4303-966a-6c210c48b1ba" />
<img width="1200" height="1600" alt="WhatsApp Image 2026-05-18 at 08 50 56" src="https://github.com/user-attachments/assets/5079bab2-43ce-4a5a-8876-1398e4e59212" />
