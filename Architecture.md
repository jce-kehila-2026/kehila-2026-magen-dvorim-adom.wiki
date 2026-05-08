<img width="552" height="917" alt="architecture1 drawio" src="https://github.com/user-attachments/assets/ad26460a-7cd9-4fdd-9310-df2b15e722ef" />


high‑level architecture of the system using a classic four‑layer layered architecture.
- The Presentation Layer handles all user interfaces for Requesters, Volunteers, Coordinators, and Admins.
- The Application Layer orchestrates system use cases through dedicated services such as case management, assignment and recommendation, authentication, notifications, statistics, and backups.
- The Business / Domain Layer contains the core business rules and policies governing cases, assignments, availability, feedback, status transitions, and authorization.
- The Infrastructure Layer provides technical services including data persistence, external communication, mapping services, file storage, backup storage, and encryption.



**Frontend**: React + JavaScript

**Backend Services**: Firebase

**Authentication**: Firebase Auth

**Database**: Firestore (NoSQL)

**Notifications**: Firebase Cloud Messaging / Email / SMS (conceptual)

**Hosting**: Firebase Hosting 