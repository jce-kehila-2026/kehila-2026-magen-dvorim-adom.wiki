# **Magen Dvorim Adom - Rescue Operations Management System**
### User Manual and System Documentation

## **Introduction**

Magen Dvorim Adom is a professional bee rescue management platform developed to digitize and optimize the process of bee relocation. The platform connects individuals reporting bee-related incidents with qualified field volunteers through a centralized system that facilitates request submission, assignment, tracking, and communication. By replacing manual workflows with an integrated digital solution, the system enhances coordination, improves service efficiency, and contributes to the protection of bee populations and environmental conservation efforts.


### Project Goal
The primary objective of this project is to transition from manual, decentralized communication (such as WhatsApp) to a unified digital case management system. This ensures efficient volunteer coordination, increased data transparency, and improved response times for every rescue operation.

### Target Audience:
The system is designed for the organization's operational staff and volunteers, while also providing a public interface for individuals who wish to report bees in distress. It centralizes the management of rescue requests, case handling, volunteer coordination, and administrative oversight in a single platform.
* Administrators: Manage system configuration, user permissions, and provide high-level oversight.
* Coordinators: Validate incoming rescue requests, monitor active cases, and assign missions to volunteers.
* Volunteer Rescuers: View and update the status of assigned rescue missions.
* Requesters: Submit reports regarding bees in distress through the public interface.


## System Requirements

### Hardware Requirements
* Desktop computer, laptop, tablet, or smartphone.
* Active internet connection.
* For administrators and coordinators, a screen resolution of 1280×720 or higher is recommended for optimal use of management features.
* No dedicated hardware is required.

### Software Requirements
* A modern web browser with JavaScript enabled, including:
> Google Chrome, Microsoft Edge, Mozilla Firefox, Safari

* Active internet connection.
* The system supports both English and Hebrew user interfaces.
* The system is designed as a responsive web application and supports desktop and mobile devices.
* No software installation is required on the user's device.
* The system is hosted on cloud services using Firebase Firestore and is accessed through a web browser.


## Installation Instructions

### Application Access
The application is available online at:
https://magen-dvorim-adom-5024e.web.app

### Special Instructions
* No installation is required.
* Users can access the system through any supported web browser.
* The application supports both English and Hebrew.
* Volunteers, Coordinators, and Administrators must receive login credentials from a system administrator.
* Requesters do not require an account and access the system through forms or links provided by the organization.
* For best performance, use the latest version of a supported browser.
* An active internet connection is required for all system functionality.


## Instructions for Users
The system has three user types: Admin, Coordinator, and Volunteer. Each role has its own view and menu, there is no shared sidebar between screens; each page manages its own navigation independently.

### **Admin**
The Admin role has the broadest permissions and will carry the main responsibility for maintaining the system after the project is handed off. The Admin's sidebar has five screens: Requests, Users, Reports, Backup, and Profile.

### Requests — Intake Forms & Case Management
This is the Admin's main working screen. It has two parts: sending/tracking intake forms, and managing the cases themselves.
- Sending an intake form to a requester:
1. Under "Send Intake Form," enter the requester's phone number.
2. Click "Create Form" — this logs the request in the system.
3. Click "Copy Link" to copy the form's URL.
4. Send the link to the requester via WhatsApp or SMS.

- Tracking sent forms: 
The "Form Tracking" panel lists every form that was sent, with the date, phone number, assigned coordinator's name, and its current status. A form can be in one of three states:
1. Sent — the form was sent to the requester but hasn't been filled out yet.
2. Returned — the requester filled out and submitted the form; it's now available as a case.
3. Expired — the link expired before the requester submitted it, so it needs to be resent.
The list can be sorted (Newest first) and filtered (All / by status).

- Managing cases: 
The "Cases" table lists all cases, and can be filtered by tab: 

All, Open, Assigned, Closed, Assigned to me — or searched by name, phone, city, or status. Columns shown: requester's name, phone, date opened, status, who it's assigned to, and feedback status.

Clicking on a case row opens a details drawer on the right with the requester's info (phone, city, street, notes) and the assigned coordinator/volunteer(s). The available actions depend on the case's status:
1. Open — the case hasn't been assigned yet. The drawer shows a volunteer recommendation model (ranked by matching score) together with a map, to help pick the best volunteer for the case. There's a button to close the case directly if needed.
2. Assigned — the case has a coordinator and/or volunteer(s) attached. From here the Admin can reassign the volunteer or change the coordinator without closing the case.
3. Closed — the case has been completed. The drawer shows closing information (closed-at date, result, closing notes, and who closed it) and a "Reopen Case" button, in case it needs to go back to active status.

Feedback status (shown per case, and inside the Closed case drawer):
Sent — a feedback-request link was sent to the requester, but no response yet.
Received — the requester submitted feedback (visible under "Feedback" in Reports).
Copy feedback link / Copy again — lets the Admin re-copy the feedback link to resend it manually if the requester didn't get it.

Users — Managing Accounts & Permissions
This is where the Admin adds, edits, and removes user accounts, and where roles/permissions are actually assigned.
Open the Users screen. It shows two counters at the top: Active and Deleted users.
Use the search bar to find a user by name, phone, or city, and use the role filter or sort order dropdowns to narrow the list.
The table lists every user with their name, phone, city, email, role (Volunteer / Coordinator / Admin), and status (Available / Unavailable).
To add a new user: click "+ Add Users" at the top right and fill in their details.
To edit a user (including changing their role): click the pencil (✏️) icon on their row. This opens the Edit User window, where you can update their full name, email, Role (dropdown: Volunteer / Coordinator / Admin), phone, occupation, city, and experience level. This is the main place to promote/demote a user's role or fix their contact details.
To remove a user: click the trash icon on their row. Removed users move to the Deleted list rather than being permanently erased.

Reports & Statistics
This screen gives a full analytical view of the organization's rescue activity. It can be filtered by status and by year, and searched by requester, city, or status. Click "Print / Export PDF" at any time to export the current view (via the browser's print dialog).
Feedback & Satisfaction — Average Rating, Total Feedbacks received, Positive Feedback percentage, count of Low Ratings, and Response Rate (the percentage of closed cases that actually received feedback).
Rating Breakdown — a bar for each star rating (1★–4★) showing how many feedbacks fell into it.
Positive vs. Low Rating — a donut chart summarizing the split between positive and low-rated feedback.
Latest Feedback — the most recent feedback cards, each showing the star rating, the comment, the city and requester's name, and a "View case →" link that jumps directly to that case.
Case Overview — Total Cases, Open Cases, Assigned Cases, Closed Cases, and the Success Rate (percentage of closed cases with a successful rescue outcome).
Cases by City — a donut chart breaking down cases by the city they came from.
Users Summary — a bar showing the split between Admins, Coordinators, and Volunteers, with a "Click to view full users table →" link back to the Users screen.

Backup
Lets the Admin export the system's data to a CSV file.
Under "Data to Export," choose what to include: All Data, or specific subsets — Users, Cases, Reports.
Under "Details to Include," choose which fields to export per record: Full Name, Email, Phone, Role, Status.
Click "Download File (.csv)" to generate and download the export.

Profile
Every user (including the Admin) has a personal profile page:
Personal Information — full name, email, and phone. Role is shown but is read-only here (roles are changed from the Users screen, not from your own profile).
Location & Availability — city, and an Availability toggle that controls whether coordinators are allowed to assign this person to active cases.


Coordinator
The Coordinator sees and manages only the cases assigned to them (permissions are scoped to their own cases).
After logging in, the coordinator lands on the My Cases / CoordinatorCases screen, showing all cases assigned to them.
Opening a case allows updating its status, assigning a volunteer to carry out the rescue, and adding handling notes.
On the Reports screen (visually identical to the Admin's, but the data is automatically filtered to only the coordinator's own cases), they can track their personal performance.
Access to Reports is via the Reports button added to the coordinator's dedicated sidebar.

Volunteer
After logging in, the volunteer lands on My Dashboard (VolunteerDashboardView), showing the cases assigned to them for handling.
On the My Cases screen (MyCasesView), they can view each call's details: location, call type, and the reporter's contact info.
Once handling of a call is complete, the volunteer marks it as "handled" and can fill out brief feedback on how it was handled.
Volunteers have no access to the Reports screen or to permission management — their view is limited to their own assigned cases.
 
 

