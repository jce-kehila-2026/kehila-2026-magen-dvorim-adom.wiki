
## **Requester**
(not a system user - does not log in)
### Submit Case Request

- Enter requester details:
Full name
Phone number
Exact location


- Enter case details:
Description
Urgency
Category



- Attach additional information (images / notes)
- Receive confirmation including case ID


### Track Case Status

- Receive system notifications on status changes


### Submit Feedback

- Administrative treatment rating (1–4)
- Evacuation/treatment ranking (1–4)
- Submit written feedback


### Receive Notifications

- reminder to fill case form (possibility)
- Reminder to submit feedback
- Notifications about case progress or resolution



## **Admin / Coordinator / Volunteer**
### Log In
- Log in using email + password
- forget password

> System validates credentials and role before access is granted


## **Volunteer**

### View Assigned Case

- Receive notification when assigned to a case (can only be assigned to 1 case at a time, only 1 active case possible)
- View case details:
Description
Location
Priority
Requester information


### Update Case Status
- Mark case as “in progress”
- Mark case as completed or failed
Describe actions taken
Submit outcome (successful / failed / partial)
פונה על ידי מתנדב
פונה לחוות החופש
נשאר במקום
ללא טיפול
Add additional notes or observations


### Manage Availability

- Set availability status (available / unavailable)
- Update working hours or preferences
- location-based availability


### View Case History

- View history of previously handled cases
- including feedback if any was given



## **Coordinator**

### Manage and Monitor Cases
- View all assigned and unassigned active cases
- Filter cases by status, priority, location, and category, and any other attributes
- View case location on map (active cases only)
- View full case history and progress timeline
- view feedback for each case handled 


### Assign and Recommend Volunteers

- Assign a volunteer to a case manually
- Request system recommendations for suitable volunteers based on:
Distance
Availability
Experience
Skills
Equipment
Success rate
**and option to add other criteria and change each criteria value**
- Modify or change volunteer assignments when required
- assign additional volunteers to a case
- Case complexity (פשוט / מורכב / מורכב מאוד)


### Monitor Case Progress

- Track case progress from creation until completion
- Update or approve case status changes
- Review volunteer progress updates and notes
- reopen case


### Send Notifications

- Send assignment notifications to volunteers
- Send case updates or reminders
[ escalation or emergency notification handling]


###Requester Form Dispatch Rules
- *Proposed structure*:
1) Coordinator enters requester phone number
2) System sends a requester form link (SMS)
3) Case status becomes: sent form
4) The system records:
sending coordinator
phone number
timestamp

- 8Restrictions*
1) Only one active form per requester phone number
2) If another coordinator attempts to send:
a) System blocks action && b) Displays: “Form already sent”
3) Requester has 30 days to complete the form
***** If requester has an open/incomplete case:
a) Cannot start a new case and:
b) Coordinators cannot resend a form

## **Admin**

### Manage Volunteers

- Insert volunteers in bulk via Excel file (XLSX), where the system parses the file and creates volunteer entities
- Insert a single volunteer manually
- Filter volunteers based on attributes (e.g., availability, experience, skills)
- Search for a volunteer using keywords or identifiers
- Delete volunteers (single or multiple selection)
- Edit volunteer attributes
- View detailed volunteer profile including: Volunteer history, Enrollment date, Last system access, attributes

### Manage Coordinators

- Insert coordinators in bulk via Excel file (XLSX)
- Insert a single coordinator manually
- Filter coordinators based on attributes
- Search coordinator
- Delete coordinators
- Edit coordinator attributes
- View coordinator profile including: Coordinator activity history, Previous and active cases handled, Enrollment date, Last system access, other attributes




### Manage Cases

- Cancel or delete cases:
If case is unassigned → delete
If assigned → mark as cancelled
- Reassign case to a different coordinator
- Reassign case to a different volunteer
- View active cases on a map (optional feature)
- View full case history
- Filter cases based on status, priority, category, or other attributes
- Search for a case
- reopen case


### View Statistics

- View number of cases submitted per week (chart)
- View percentage of successfully treated cases within: (1 month, 3 months, 6 months, 1 year)
- View case distribution by status (unassigned, in progress, successful, failed)
- View percentage of volunteers who participated in cases within selected time ranges
- View feedback statistics:
Administrative treatment rating (1–4)
Evacuation/treatment ranking (1–4)
Aggregated charts
- Ability to view individual feedback entries
- Export statistics data


### Perform System Backup

1. System collects all relevant system data:
Volunteers
Coordinators
Cases and case history
Feedback
System configuration
2. System encrypts and stores backup securely
- Backup modes:
a. Automatic (daily / every 3 days / weekly / monthly / never)
b. Manual
- View last backup execution date
- Choose backup type:
1. Full backup
2. Incremental backup
- Download backup file


### Receive Backup Reminder

- If automatic backup is disabled:
Admin sets reminder method (phone / email)
Admin sets reminder frequency (daily / weekly / monthly / quarterly)
System sends reminders when backup has not been performed


