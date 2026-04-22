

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

<html>
<body>
<!--StartFragment--><hr data-start="110" data-end="113">
<h1 data-section-id="1sszwom" data-start="115" data-end="131"> Coordinator</h1>
<h2 data-section-id="ybgtbv" data-start="133" data-end="154">Responsibilities</h2>
<ul data-start="155" data-end="778">
<li data-section-id="svp3d5" data-start="155" data-end="187">
Receive and review new cases
</li>
<li data-section-id="hy07pj" data-start="188" data-end="265">
View, filter, and track all cases based on status, priority, and location
</li>
<li data-section-id="lnjdtl" data-start="266" data-end="412">
Assign and recommend the most suitable volunteer based on:
<ul data-start="329" data-end="412">
<li data-section-id="mkczm3" data-start="329" data-end="341">
distance
</li>
<li data-section-id="yni9kp" data-start="344" data-end="360">
availability
</li>
<li data-section-id="1b12s2e" data-start="363" data-end="377">
experience
</li>
<li data-section-id="1nlb5lu" data-start="380" data-end="393">
equipment
</li>
<li data-section-id="f7w0vd" data-start="396" data-end="412">
success rate
</li>
</ul>
</li>
<li data-section-id="1oy8wjg" data-start="413" data-end="457">
Modify or change assignments when needed
</li>
<li data-section-id="8jk8w3" data-start="458" data-end="500">
Monitor case progress until completion
</li>
<li data-section-id="19vccnn" data-start="501" data-end="577">
Identify:
<ul data-start="515" data-end="577">
<li data-section-id="pb0d04" data-start="515" data-end="535">
unassigned cases
</li>
<li data-section-id="1wg17y3" data-start="538" data-end="555">
delayed cases
</li>
<li data-section-id="gunm6d" data-start="558" data-end="577">
difficult cases
</li>
</ul>
</li>
<li data-section-id="4nuvpr" data-start="578" data-end="627">
View case location on map (active cases only)
</li>
<li data-section-id="1xnqd4e" data-start="628" data-end="706">
Review full case history (status changes, assignments, treatment progress)
</li>
<li data-section-id="g4sdt3" data-start="707" data-end="778">
Send notifications to volunteers (assignment / updates / reminders)
</li>
</ul>
<hr data-start="780" data-end="783">
<h2 data-section-id="1n4mc1c" data-start="785" data-end="803"> System Access</h2>
<ul data-start="804" data-end="958">
<li data-section-id="wal6lu" data-start="804" data-end="848">
The Coordinator has access to the system
</li>
<li data-section-id="y4vb4j" data-start="849" data-end="883">
Must log in to perform actions
</li>
<li data-section-id="b652ig" data-start="884" data-end="958">
Role-based permissions (Coordinator only sees relevant cases and data)

<li data-section-id="1ija9s2" data-start="1026" data-end="1068">
Phone Number + OTP (Verification Code)
</li>
<li data-section-id="1f9fumo" data-start="1069" data-end="1089">
Email + Password
</li>
<li data-section-id="1iufoup" data-start="1090" data-end="1107">
ID + Password
</li>
<li data-section-id="2g5k04" data-start="1108" data-end="1119">
Face ID
</li>
</ul>
<hr data-start="1121" data-end="1124">
<h1 data-section-id="dsnw7i" data-start="1126" data-end="1160"> Use Cases and Functionalities</h1>
<h2 data-section-id="1qmzhaw" data-start="1162" data-end="1183"> Assign Volunteer</h2>
<ul data-start="1184" data-end="1278">
<li data-section-id="7nioge" data-start="1184" data-end="1195">
case_id
</li>
<li data-section-id="kt0utu" data-start="1196" data-end="1212">
volunteer_id
</li>
<li data-section-id="x2tun4" data-start="1213" data-end="1231">
coordinator_id
</li>
<li data-section-id="vm1xvm" data-start="1232" data-end="1247">
assigned_at
</li>
<li data-section-id="471d2x" data-start="1248" data-end="1278">
notification_sent (optional)
</li>
</ul>
<hr data-start="1280" data-end="1283">
<h2 data-section-id="qkjgt" data-start="1285" data-end="1309"> Recommend Volunteer</h2>
<ul data-start="1310" data-end="1455">
<li data-section-id="1o06e9q" data-start="1310" data-end="1327">
case_location
</li>
<li data-section-id="1vn9eq" data-start="1328" data-end="1350">
volunteer_location
</li>
<li data-section-id="mkczm3" data-start="1351" data-end="1363">
distance
</li>
<li data-section-id="yni9kp" data-start="1364" data-end="1380">
availability
</li>
<li data-section-id="xou5nu" data-start="1381" data-end="1391">
skills
</li>
<li data-section-id="1b12s2e" data-start="1392" data-end="1406">
experience
</li>
<li data-section-id="1nlb5lu" data-start="1407" data-end="1420">
equipment
</li>
<li data-section-id="4w8e8m" data-start="1421" data-end="1437">
success_rate
</li>
<li data-section-id="w20yqx" data-start="1438" data-end="1455">
ranking_score
</li>
</ul>
<hr data-start="1457" data-end="1460">
<h2 data-section-id="15h0keo" data-start="1462" data-end="1489"> Change Case Assignment</h2>
<ul data-start="1490" data-end="1639">
<li data-section-id="7nioge" data-start="1490" data-end="1501">
case_id
</li>
<li data-section-id="rexc9d" data-start="1502" data-end="1522">
new_volunteer_id
</li>
<li data-section-id="44yplo" data-start="1523" data-end="1548">
previous_volunteer_id
</li>
<li data-section-id="x2tun4" data-start="1549" data-end="1567">
coordinator_id
</li>
<li data-section-id="f0ejh3" data-start="1568" data-end="1583">
case_status
</li>
<li data-section-id="oqaq0w" data-start="1584" data-end="1598">
changed_at
</li>
<li data-section-id="15lbsrk" data-start="1599" data-end="1617">
reason / notes
</li>
<li data-section-id="f7qhva" data-start="1618" data-end="1639">
notification_sent
</li>
</ul>
<hr data-start="1641" data-end="1644">
<h2 data-section-id="1g1ibh6" data-start="1646" data-end="1665"> View All Cases</h2>
<ul data-start="1666" data-end="1826">
<li data-section-id="7nioge" data-start="1666" data-end="1677">
case_id
</li>
<li data-section-id="1ujvpse" data-start="1678" data-end="1693">
description
</li>
<li data-section-id="hfcy45" data-start="1694" data-end="1706">
location
</li>
<li data-section-id="1e4xal8" data-start="1707" data-end="1717">
status
</li>
<li data-section-id="a0w1ot" data-start="1718" data-end="1743">
assigned_volunteer_id
</li>
<li data-section-id="16ps6si" data-start="1744" data-end="1758">
created_at
</li>
<li data-section-id="90asm2" data-start="1759" data-end="1771">
priority
</li>
<li data-section-id="1unj2fr" data-start="1772" data-end="1786">
updated_at
</li>
<li data-section-id="5wrsaz" data-start="1787" data-end="1813">
volunteer_name / phone
</li>
<li data-section-id="drg35k" data-start="1814" data-end="1826">
category
</li>
</ul>
<h3 data-section-id="185x62x" data-start="1828" data-end="1854">+ Additional Features:</h3>
<ul data-start="1855" data-end="1967">
<li data-section-id="1c9ryiw" data-start="1855" data-end="1897">
filter by status / priority / location
</li>
<li data-section-id="l02itl" data-start="1898" data-end="1930">
search by case_id / location
</li>
<li data-section-id="fu4hp7" data-start="1931" data-end="1967">
sort by date / priority / status
</li>
</ul>
<hr data-start="1969" data-end="1972">
<h2 data-section-id="19orhg4" data-start="1974" data-end="1992"> View Case Map</h2>
<ul data-start="1993" data-end="2142">
<li data-section-id="7nioge" data-start="1993" data-end="2004">
case_id
</li>
<li data-section-id="hfcy45" data-start="2005" data-end="2017">
location
</li>
<li data-section-id="o2gfs" data-start="2018" data-end="2030">
latitude
</li>
<li data-section-id="nite4r" data-start="2031" data-end="2044">
longitude
</li>
<li data-section-id="1e4xal8" data-start="2045" data-end="2055">
status
</li>
<li data-section-id="a0w1ot" data-start="2056" data-end="2081">
assigned_volunteer_id
</li>
<li data-section-id="1unj2fr" data-start="2082" data-end="2096">
updated_at
</li>
<li data-section-id="1i811qk" data-start="2097" data-end="2142">
map_marker (color based on priority/status)
</li>
</ul>
<h3 data-section-id="wet68g" data-start="2144" data-end="2159">+ Features:</h3>
<ul data-start="2160" data-end="2224">
<li data-section-id="1wuees4" data-start="2160" data-end="2186">
show active cases only
</li>
<li data-section-id="1t5d296" data-start="2187" data-end="2224">
optional: show volunteer location
</li>
</ul>
<hr data-start="2226" data-end="2229">
<h2 data-section-id="11ujl6y" data-start="2231" data-end="2253"> View Case History</h2>
<ul data-start="2254" data-end="2414">
<li data-section-id="13u30yg" data-start="2254" data-end="2268">
history_id
</li>
<li data-section-id="7nioge" data-start="2269" data-end="2280">
case_id
</li>
<li data-section-id="4hqj5i" data-start="2281" data-end="2291">
action
</li>
<li data-section-id="15v2318" data-start="2292" data-end="2308">
performed_by
</li>
<li data-section-id="rsqj6u" data-start="2309" data-end="2322">
timestamp
</li>
<li data-section-id="hxt976" data-start="2323" data-end="2342">
previous_status
</li>
<li data-section-id="u0ee73" data-start="2343" data-end="2357">
new_status
</li>
<li data-section-id="44yplo" data-start="2358" data-end="2383">
previous_volunteer_id
</li>
<li data-section-id="rexc9d" data-start="2384" data-end="2404">
new_volunteer_id
</li>
<li data-section-id="gw6zyj" data-start="2405" data-end="2414">
notes
</li>
</ul>
<h3 data-section-id="1b064cz" data-start="2416" data-end="2429">includes:</h3>
<ul data-start="2430" data-end="2535">
<li data-section-id="z8uldl" data-start="2430" data-end="2449">
request created
</li>
<li data-section-id="gv8m2o" data-start="2450" data-end="2472">
volunteer assigned
</li>
<li data-section-id="p5yve4" data-start="2473" data-end="2489">
reassignment
</li>
<li data-section-id="1vu9jxp" data-start="2490" data-end="2511">
treatment started
</li>
<li data-section-id="1xxq28x" data-start="2512" data-end="2535">
treatment completed
</li>
</ul>
<hr data-start="2537" data-end="2540">
<h2 data-section-id="pxexeo" data-start="2542" data-end="2565"> Update Case Status</h2>
<ul data-start="2566" data-end="2746">
<li data-section-id="7nioge" data-start="2566" data-end="2577">
case_id
</li>
<li data-section-id="u0ee73" data-start="2578" data-end="2592">
new_status
</li>
<li data-section-id="hxt976" data-start="2593" data-end="2612">
previous_status
</li>
<li data-section-id="15v2318" data-start="2613" data-end="2629">
performed_by
</li>
<li data-section-id="1unj2fr" data-start="2630" data-end="2644">
updated_at
</li>
<li data-section-id="gw6zyj" data-start="2645" data-end="2654">
notes
</li>
<li data-section-id="1rl8dt8" data-start="2655" data-end="2686">
completed_at (if completed)
</li>
<li data-section-id="1udgod9" data-start="2687" data-end="2716">
failed_reason (if failed)
</li>
<li data-section-id="c4kkm6" data-start="2717" data-end="2746">
difficult_flag (optional)
</li>
</ul>
<hr data-start="2748" data-end="2751">
<h1 data-section-id="bkqvjc" data-start="2753" data-end="2778"> Volunteer Monitoring</h1>
<ul data-start="2780" data-end="2933">
<li data-section-id="ca0l1i" data-start="2780" data-end="2806">
View volunteer profile
</li>
<li data-section-id="10d6qt7" data-start="2807" data-end="2840">
View volunteer previous cases
</li>
<li data-section-id="14ji230" data-start="2841" data-end="2872">
View volunteer success rate
</li>
<li data-section-id="fogu8s" data-start="2873" data-end="2904">
View volunteer availability
</li>
<li data-section-id="1u239du" data-start="2905" data-end="2933">
Track volunteer activity
</li>
</ul>
<hr data-start="2935" data-end="2938">
<h1 data-section-id="1n36z0p" data-start="2940" data-end="2965"> Data Storage Mapping</h1>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Use Case | Stored In
-- | --
Assign Volunteer | Cases, Volunteers
Change Assignment | Cases, CaseHistory
View All Cases | Cases, Volunteers
View Case Map | Cases
View Case History | CaseHistory
Update Status | Cases, CaseHistory

</div></div>
<hr data-start="3241" data-end="3244">
<h1 data-section-id="16owv0k" data-start="3246" data-end="3275"> Data Flow (System Logic)</h1>
<h2 data-section-id="ej5rfa" data-start="3277" data-end="3297">Assign Volunteer:</h2>
<ol data-start="3298" data-end="3506">
<li data-section-id="1e0bbtb" data-start="3298" data-end="3327">
Coordinator selects case
</li>
<li data-section-id="rufmjk" data-start="3328" data-end="3361">
System recommends volunteers
</li>
<li data-section-id="z9rs54" data-start="3362" data-end="3396">
Coordinator assigns volunteer
</li>
<li data-section-id="vowvg2" data-start="3397" data-end="3436">
System updates case in Cases table
</li>
<li data-section-id="7v2p9f" data-start="3437" data-end="3475">
System logs action in CaseHistory
</li>
<li data-section-id="1dphlx6" data-start="3476" data-end="3506">
System sends notification
</li>
</ol>
<hr data-start="3508" data-end="3511">
<h2 data-section-id="5vcu7i" data-start="3513" data-end="3535">Update Case Status:</h2>
<ol data-start="3536" data-end="3682">
<li data-section-id="sq4e8m" data-start="3536" data-end="3567">
Coordinator updates status
</li>
<li data-section-id="trzlz2" data-start="3568" data-end="3599">
System updates case status
</li>
<li data-section-id="1te8sp8" data-start="3600" data-end="3643">
If completed → removed from active map
</li>
<li data-section-id="nkkcle" data-start="3644" data-end="3682">
System logs action in CaseHistory
</li>
</ol>
<!--EndFragment-->
</body>
</html>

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