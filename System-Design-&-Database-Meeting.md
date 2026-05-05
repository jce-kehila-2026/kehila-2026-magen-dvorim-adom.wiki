# System Design & Database Meeting Summary

## 1. Overview

This document summarizes the main system design and database decisions discussed with the Zaev.
---

## 2. Project Plan

- Current week: finalize the database design and structure.
- Next week: begin implementation.
- Final goal: deliver a working system by the end of the academic year.

The focus is on building a strong foundation before starting the coding phase.

---

## 3. UI/UX Requirements

The system must be highly user-friendly on both:

- Mobile devices
- Laptop/computer screens

This is especially important because volunteers usually work in the field and mainly use mobile phones.

The interface should be:

- Simple
- Clear
- Mobile-friendly
- Easy to use without long scrolling

---

## 4. Users, Roles, and Friends

### 4.1 System Users

The users who can log into the system are:

- Admin
- Coordinator
- Volunteer

These users are stored in the `User` table.

### 4.2 Friends / ידידים

Friends are not volunteers.

They are people who are interested in the organization, but they do not actively handle cases.

Friends:

- Do not log in
- Do not receive cases
- Do not perform actions in the system
- May only view public content, such as homepage/news, if such a feature is added later

Friends should be stored in a separate `Friend` table only for:

- Statistics
- Reports
- Managing lists of interested people

---

## 5. Roles Design

Roles should be stored in a separate `Role` table instead of being hardcoded.

Initial roles:

- Admin
- Coordinator
- Volunteer

This allows the admin/system to manage roles more flexibly in the future.

---

## 6. Database Structure Overview

The database was updated according to the meeting notes.

Main decisions:

- Remove `CaseHistory`
- Add separate tables for `Status` and `Result`
- Add separate table for `Friend`
- Add `case_complexity`
- Add required height fields
- Add feedback structure
- Add equipment structure
- Add rescue counters for volunteers

### updated sql tables:
[Photo (2).pdf](https://github.com/user-attachments/files/27382488/Photo.2.pdf)
