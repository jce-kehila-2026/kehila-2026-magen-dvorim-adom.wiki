

# Admin
## manage volunteers

- insert bulk volunteers (excel sheet) translate list (type xlsx) to objects of volunteers
- insert single volunteer as an object
- filter volunteers based on attributes 
- search volunteer
- delete volunteers (select and delete)
- edit volunteer attributes
- (for each volunteer) view volunteer history / previous cases / enrolment date / last visited the web app / possibly more things


## manage coordinators 
- insert bulk coordinators (excel sheet) translate list (type xlsx) to objects of coordinators
- insert single coordinator as an object
- filter coordinators based on attributes 
- search coordinator
- delete coordinator (select and delete)
- edit coordinator attributes
- (for each coordinator) view coordinator history / previous and active cases / enrolment date / last visited web app / possibly more things

## manage cases
- delete / cancel cases (only active ones that havent been assigned to volunteer (deleted) , if assigned, mark as canceled)
- assign case to a different coordinator 
- assign case to a different volunteer
- view active cases on map (optional)
- view case history (option to filter cases based on case attributes)
- search case

## view statistics 
- number of cases submitted chart per week
- % of treated successful cases ( 1 month / 3 months / 6 months / 1 year )
- chart of case numbers based on status (unassigned, in progress, successful, failed)
- % of volunteers who participated in treating a case in the past ( 1 month / 3 months / 6 months / 1 year )
- feedback history view (the administrative treatment and the treatment of evacuation ranking 1 2 3 4 ) column chart + ability to view separate feedbacks 
- ability to export all the above 

## perform system backup
- System collects all relevant system data: Volunteers, Coordinators, Cases and case history, Feedback and statistics, System configuration
- System encrypts and stores the backup securely
- can be automatic (set to every day / 3 days / week / month / never)
- can be done manually 
- show last backup date
- option to do full backup or incremental backup (only what changed since last backup)
- download backup file

## receive backup reminder
- if backup isnt set to automatic, must set when to receive a backup reminder via admin phone number / email and how often ( day, 3 days, week, month, 3 months) 

# Admin & Coordinator & Volunteer
## log in
- log in via id number and receive verification number via registered phone number to type in and enter (possibility 1)
- log in via email (possibility)
# Coordinator

## Responsibilities
- Receive and review new cases  
- View, filter, and track all cases based on status, priority, and location  
- Assign and recommend the most suitable volunteer based on:
  - distance  
  - availability  
  - experience  
  - equipment  
  - success rate  
- Modify or change assignments when needed  
- Monitor case progress until completion  
- Identify:
  - unassigned cases  
  - delayed cases  
  - difficult cases  
- View case location on map (active cases only)  
- Review full case history (status changes, assignments, treatment progress)  
- Send notifications to volunteers (assignment / updates / reminders)  

---

## System Access
- The Coordinator has access to the system  
- Must log in to perform actions  
- Role-based permissions (Coordinator only sees relevant cases and data)  
- Authentication methods:
  - Phone Number + OTP (Verification Code)  
  - Email + Password  
  - ID + Password  
  - Face ID  

---

# Use Cases and Functionalities

## Assign Volunteer
- case_id  
- volunteer_id  
- coordinator_id  
- assigned_at  
- notification_sent (optional)  

---

## Recommend Volunteer
- case_location  
- volunteer_location  
- distance  
- availability  
- skills  
- experience  
- equipment  
- success_rate  
- ranking_score  

---

## Change Case Assignment
- case_id  
- new_volunteer_id  
- previous_volunteer_id  
- coordinator_id  
- case_status  
- changed_at  
- reason / notes  
- notification_sent  

---

## View All Cases
- case_id  
- description  
- location  
- status  
- assigned_volunteer_id  
- created_at  
- priority  
- updated_at  
- volunteer_name / phone  
- category  

### + Additional Features:
- filter by status / priority / location  
- search by case_id / location  
- sort by date / priority / status  

---

## View Case Map
- case_id  
- location  
- latitude  
- longitude  
- status  
- assigned_volunteer_id  
- updated_at  
- map_marker (color based on priority/status)  

### + Features:
- show active cases only  
- optional: show volunteer location  

---

## View Case History
- history_id  
- case_id  
- action  
- performed_by  
- timestamp  
- previous_status  
- new_status  
- previous_volunteer_id  
- new_volunteer_id  
- notes  

### includes:
- request created  
- volunteer assigned  
- reassignment  
- treatment started  
- treatment completed  

---

## Update Case Status
- case_id  
- new_status  
- previous_status  
- performed_by  
- updated_at  
- notes  
- completed_at (if completed)  
- failed_reason (if failed)  
- difficult_flag (optional)  

---

# Volunteer Monitoring
- View volunteer profile  
- View volunteer previous cases  
- View volunteer success rate  
- View volunteer availability  
- Track volunteer activity  

---

# Data Storage Mapping
| Use Case            | Stored In       |
|---------------------|-----------------|
| Assign Volunteer    | Cases, Volunteers |
| Change Assignment   | Cases, CaseHistory |
| View All Cases      | Cases, Volunteers |
| View Case Map       | Cases |
| View Case History   | CaseHistory |
| Update Status       | Cases, CaseHistory |

---

# Data Flow (System Logic)

## Assign Volunteer:
1. Coordinator selects case  
2. System recommends volunteers  
3. Coordinator assigns volunteer  
4. System updates case in Cases table  
5. System logs action in CaseHistory  
6. System sends notification  

---

## Update Case Status:
1. Coordinator updates status  
2. System updates case status  
3. If completed → removed from active map  
4. System logs action in CaseHistory  


##  Requester

### Submit Case Request
- Enter requester information (full name, phone number, exact location)
- Enter case details (description, urgency, category)
- Attach additional information if needed (images, notes)
- Receive confirmation after submitting the request (case ID, success message)

### Track Case Status
- View current status (unassigned, in progress, completed, cancelled)
- View assigned volunteer details (name, contact – optional)
- Receive updates and notifications about case progress

### Submit Feedback
- Rate the service (1–5)
- Add comments about the experience
- Feedback is stored and used for statistics and system improvement

### Receive Reminders & Notifications
- Reminders to submit feedback if not submitted
- Notifications about case updates and status changes


## Volunteer

### View Assigned Case
- Receive notification when assigned to a case
- View case details (description, location, priority, requester info)

### Update Case Status
- Mark the case as in progress
- Mark the case as completed or failed
- Add notes during or after handling the case

### Submit Case Results
- Describe actions taken
- Add outcome details (successful / failed / partial)
- Include additional notes or observations

### Receive Notifications
- Assignment notifications
- Reminders to update or complete the case
- Updates from coordinator

### View Case History
- View previous cases handled
- Review performance and past activity

### Manage Availability
- Set availability status (available/unavailable)
- Update working hours or preferences

## Data Flow – Requester

Submit Case Request:
Requester enters data
System validates input
System creates case in Cases table
System assigns case_id
System logs action in CaseHistory
The system sends confirmation

Track Case Status:
Requester requests status
System fetches data from the Cases table
System returns status and assigns volunteer info

Submit Feedback:
Requester submits rating
The system stores feedback in the Feedback table
System links it to case_id


## Data Flow – Volunteer

View Assigned Case:
Volunteer logs in
System retrieves assigned cases from the Cases table
System displays case details

Update Case Status:
Volunteer updates status
System updates the Cases table
System logs action in CaseHistory

Submit Case Results:
Volunteer submits results
System updates the case outcome
System stores notes in CaseHistory

## Use Case Data – Requester

Submit Case:
- requester_name
- phone_number
- location
- description
- urgency
- category
- attachments

Feedback:
- rating
- comment
- case_id


## Use Case Data – Volunteer

Update Status:
- case_id
- new_status
- notes

Submit Results:
- case_id
- result (success / failed / partial)
- description
- additional_notes

Availability:
- volunteer_id
- status
- working_hours