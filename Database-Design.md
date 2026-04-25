# Database Design

## ER Diagram
[Photo.pdf](https://github.com/user-attachments/files/27086691/Photo.pdf)

---

## Overview
The system database is designed to manage cases, users, assignments, and related operations.  
It follows a relational structure where each entity represents a core component of the system.

---

## Entities

The system consists of the following entities, as defined in the ER Diagram.

---

### Requester
Represents the person who submits a case to the system.

- requester_id (PK)
- first_name
- last_name
- phone
- email

---

### User
Represents all system users, including admin, coordinators, and volunteers.  
Each user is assigned a specific role that defines their permissions and responsibilities within the system.

- user_id (PK)
- full_name
- email
- password
- phone
- role (admin / coordinator / volunteer)
- is_active

---

### Case
Represents a reported bee-related incident.

- case_id (PK)
- requester_id (FK)
- coordinator_id (FK)
- insect_type
- sprayed_status
- previous_request
- previous_coordinator_name
- city
- street
- house_number
- floor_or_height
- waze_location
- swarm_location_description
- first_seen_date
- requester_notes
- status
- result
- created_at
- closed_at
- reopened_at

---

### VolunteerAssignment
Represents the assignment of a volunteer to a case.

- assignment_id (PK)
- case_id (FK)
- volunteer_id (FK)
- assigned_by_coordinator_id (FK)
- assigned_at
- status

---

### Equipment
Represents tools used in handling cases.

- equipment_id (PK)
- name

---

### CaseEquipment
Represents the relationship between cases and equipment.

- case_id (FK)
- equipment_id (FK)

---

### Feedback
Stores feedback after case completion.

- feedback_id (PK)
- case_id (FK)
- rating
- comments
- created_at

---

### CaseImage
Stores images related to a case.

- image_id (PK)
- case_id (FK)
- image_url
- uploaded_at

---

### CaseHistory
Tracks changes made to a case.

- history_id (PK)
- case_id (FK)
- changed_by_admin_id
- changed_by_coordinator_id
- old_status
- new_status
- note
- changed_at

---

### RecommendationCriterion
Defines criteria used for volunteer recommendation.

- criterion_id (PK)
- name
- weight
- is_active
- created_by_admin_id

---

## Relationships

- A Requester can submit multiple cases  
- Each case is managed by one Coordinator  
- A case can be assigned to a Volunteer through VolunteerAssignment  
- A case can have multiple CaseHistory records  
- A case can have multiple CaseImage entries  
- A case can be associated with multiple Equipment items (via CaseEquipment)  
- A case can receive Feedback after completion  
- RecommendationCriterion is managed by Admin  

---

## Data Flow (Case Lifecycle)

1. A requester submits a case  
2. The case is stored in the database  
3. A coordinator reviews the case  
4. A volunteer is assigned to the case  
5. The volunteer handles the case  
6. The case status is updated  
7. All changes are recorded in CaseHistory  
8. The case is completed or closed  
9. Feedback is submitted  