## **User**

- **user_id** PK           INT
- **full_name**            VARCHAR NOT NULL
- **email**               VARCHAR NOT NULL
- **password**            VARCHAR NOT NULL
- **phone**                VARCHAR
- **occupation**           VARCHAR
- **city**               VARCHAR
- **role**                 VARCHAR NOT NULL 
> values: 'admin', 'coordinator', 'volunteer' (CONSTANTS, not FK)
- **experience_level**     VARCHAR
- **has_height_license**   BOOLEAN
- **total_rescues**        INT
- **is_available**         BOOLEAN
- **created_at**           DATETIME

## **Case**

- **case_id** PK               INT

- **requester_first_name**     VARCHAR NOT NULL
- **requester_last_name**      VARCHAR NOT NULL
- **requester_phone**          VARCHAR NOT NULL

- **city**                     VARCHAR NOT NULL
- **street**                   VARCHAR
- **house_number**             VARCHAR
- **location_description**     TEXT
- **height_from_ground**       DECIMAL
- **navigation_link**          VARCHAR
> optional: Waze / Google Maps / other URL
- **urgency**                 VARCHAR
> values: 'low', 'medium', 'high'
- **first_seen**               varchar
- **status**                   VARCHAR NOT NULL
> values: 'open', 'in_progress', 'closed'
- **result**                   VARCHAR
> values like: 'evacuated', 'left_in_place', etc.
- **coordinator_id** FK        INT → User(user_id)
- **case_complexity**          VARCHAR
> values: 'simple', 'complex', 'very_complex'
- **opened_at**                DATETIME
- **closed_at**                DATETIME


## **Assignment**

- **assignment_id** PK         INT
- **case_id** FK               INT → Case(case_id)
- **volunteer_id** FK          INT → User(user_id)
- **coordinator_id** FK        INT → User(user_id)
- **required_equipment**       TEXT
> includes predefined selection + "other" free text
- **notes**                    TEXT
- **assigned_at**              DATETIME



## **IntakeForm**

- **intake_form_id** PK        INT
- **requester_phone**          VARCHAR NOT NULL
- **coordinator_id** FK        INT → User(user_id)
- **status**                   VARCHAR NOT NULL
> 'sent', 'submitted', 'expired'
- **case_id** FK               INT → Case(case_id)
- **sent_at**                  DATETIME
- **expires_at**               DATETIME
- **submitted_at**             DATETIME


## **Feedback**

- **feedback_id** PK           INT
- **case_id** FK               INT → Case(case_id)
- **administrative_rating**    INT NOT NULL
- **evacuation_rating**        INT NOT NULL
- **comments**                 TEXT
- **submitted_at**               DATETIME

## **BackupLog**

- **backup_log_id** PK         INT
- **backup_type**              VARCHAR
> 'manual', 'automatic'
- **performed_by** FK          INT → User(user_id)
- **executed_at**              DATETIME