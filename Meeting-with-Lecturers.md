**🔹 Core Idea**
Start with database design, NOT the application.

First understand what data exists, who uses it, and how it flows.

**🔹 User Identification & Login**

Use phone number as main identifier (better than name/email).

__For regular users:__

Allow login without password (guest-like).

But must verify identity (e.g., SMS verification / “prove you’re human”).

__For admin:__

Must have stronger authentication (password).

Admin has extra permissions and visibility.

**🔹 Roles (Very Important)**

_System has multiple roles:_

Volunteer (מתנדב)

Friend/supporter (ידיד)

Admin

__Need to define:__

What each role can see/do

How roles are connected

**🔹 Data Modeling (Database)**

__Must decide what fields to store for each entity, e.g. volunteers:__

Phone number

Area/location

Availability (hours)

Skills / specialization

Cannot design DB without knowing exact use cases.

**🔹 Use Cases → Data**

__Go through each use case and ask:__

What data is needed?

Who enters it?

Where is it stored?

Example:

User fills form → where does it go?

Request → which table?

**🔹 Existing System Confusion**

__There are unclear concepts like:__

Volunteer vs Friend (ידיד)

Active vs passive roles

Need to clarify with client:

What each role actually means

How they interact

**🔹 Data Flow Questions**

_When user submits data:_

Where is it saved?

Is it a request? volunteer? friend?

Must define clear data flow → DB structure

**🔹 Excel Integration**

__Admin wants:__

Add volunteers manually OR Upload Excel (bulk import)

Therefore:

DB structure must match Excel format exactly

Consider import/export to Excel

**🔹 Scale**

Current data:

~350 volunteers

So:

__Bulk upload is preferred__

**🔹 Architecture (High-Level)**

Must define:

What is stored in database

What is handled in application

Architecture includes:

Roles

Data ownership

Data flow between components


**🔹 Next Steps (What YOU should do now)**

__Identify all entities (Volunteer, Admin, etc.)__

Define fields for each

Go over all use cases

Understand data flow

Design database schema

Only then → start building the system

**🔹 Key Message from Instructor**


“If you have the database right, building the software is easy.”