#  System Design & Database Meeting Summary

##  Overview

This document summarizes the key decisions and requirements discussed during the meeting with the organization representative.


# 1. Project Plan

* **Current Week:** Finalize the Database design and structure
* **Next Week:** Begin implementation (coding phase)
* **Goal:** A fully working system by the end of the academic year
---

# 2. Users & Roles

## 2.1 System Users

Users who can log into the system:

* **Admin**
* **Coordinator**
* **Volunteer**

These users are stored in the `User` table.

---

## 2.2 Friends (ידידים)

* Not system users
* Do not log in
* Used for:

  * Events
  * Notifications
  * Community engagement

👉 Stored in a **separate table (`Friend`)**

---

# 3. Roles Design

Current roles:

* Admin
* Coordinator
* Volunteer

💡 Recommendation:

* Use a **separate Roles table** (instead of hardcoding) for future flexibility

---

# 4. Case Workflow

## 4.1 Case Creation Flow

1. Requester contacts a Coordinator (phone call)
2. Coordinator sends a form 
3. If the form is **not submitted → no Case is created**
4. If submitted → Case is created in the system

---

## 4.2 Important Rules

* A requester **cannot open multiple cases** for the same issue

* A requester **cannot contact multiple coordinators simultaneously**

* If another coordinator attempts:

  * System must block and indicate the active coordinator

* Multiple swarms at the same location:

  * Treated as **one case** (details written in notes)

---

# 5. Status vs Result

## 5.1 Status (Process State)

* No volunteer assigned
* Form sent
* Form returned
* Volunteer assigned
* Case closed
* No treatment

---

## 5.2 Result (Final Outcome)

* Handled by volunteer
* Transferred to sanctuary

---

## 5.3 Key Rule

* **Status** = current stage of the case
* **Result** = final outcome (only when case is closed)

---

## 5.4 Implementation

Use database tables:

```sql
Status(status_id, name_he)
Result(result_id, name_he)
```

---

# 6. Case Data Structure

Key fields:

```sql
Case (
  case_id,
  requester_id,
  coordinator_id,
  status_id,
  result_id,

  case_complexity, -- Simple / Complex / Very Complex

  floor_number,
  height_meters,

  form_sent_at,
  form_submitted_at,
  assigned_at,
  closed_at,

  consent_accepted,

  created_at,
  updated_at
)
```

---

# 7. Case History

❌ **Removed**

Reason:

* Not required for statistics
* Increases storage significantly
* All necessary timestamps are already stored in `Case`

---

# 8. Dashboard vs Reports

## 8.1 Dashboard

* Visual statistics (charts)
* Filtered by date range

## 8.2 Reports

* Detailed lists
* Printable / exportable

---

# 9. Volunteers Screen

Admin/Coordinator must be able to search volunteers by:

* Name
* City
* Number of rescues

Additional fields:

```sql
total_rescues
rescues_last_year
city
```

---

# 10. Availability vs Activity

* `is_available` → currently available to take cases
* `is_active` → still part of the organization

---

# 11. Case Complexity

Values:

* Simple
* Complex
* Very Complex

Used for:

* Matching volunteers
* Determining required equipment
* Future AI-based recommendations

---

# 12. Equipment

## 12.1 Scope

* Only basic structure required now
* No full inventory management

## 12.2 Tables

```sql
EquipmentType (equipment_type_id, name)

CaseRequiredEquipment (
  case_id,
  equipment_type_id,
  quantity,
  notes
)
```

Examples:

* Ladder
* Beehive
* Bee vacuum

---

# 13. Assignment

```sql
Assignment (
  assignment_id,
  case_id,
  volunteer_id
)
```

---

# 14. Consent

* Mandatory before form submission
* Without consent → form cannot be submitted → no case is created

---

# 15. Feedback

```sql
Feedback (
  feedback_id,
  case_id,

  administrative_rating,
  evacuation_rating,

  comments
)
```

Rating scale:

* Very satisfied
* Satisfied
* Neutral
* Not satisfied

---

# 16. UI/UX Requirements

* Must be **mobile-friendly**
* Volunteers primarily use mobile devices
* Avoid long scrolling
* Keep interface simple and clear

---

# 17. System Philosophy

* Phone communication is primary
* System supports (does not replace) real-world workflow

---

# 18. Future Enhancements (Optional)

* AI-based knowledge module
* Volunteer recommendation system
* Equipment inventory management
* Friends/news module

---

# ✅ Final Notes

Focus on:

* Clean and well-structured database
* Correct workflow logic
* Mobile-first design

Avoid:

* Overcomplication
* Unnecessary features at this stage

---
