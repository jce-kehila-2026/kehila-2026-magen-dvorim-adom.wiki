## Test Cases

Note: Actual results are filled based on unit and integration testing performed during development

top tests are ones that have been actually done, bottom ones without actual result are to be done / future tests

| Test ID | Test description | Pre-Condition | Test Steps | Test Data | Expected Results | Actual Results | Pass / Fail |
|--------|----------------|---------------|------------|-----------|-----------------|----------------|-------------|
| TC1 | Create case successfully | Valid intake form exists | Open form → Fill required fields → Submit | Valid requester + location data | Case is created and saved in DB | Case successfully created and stored in Firestore | Pass |
| TC2 | Prevent duplicate active case | Existing open case | Attempt to create another case | Same requester phone | System blocks creation with error | Duplicate case correctly blocked with error message | Pass |
| TC3 | Required field validation | None | Submit form with missing fields | Missing name/city | Error displayed, no case created | Validation error displayed, submission blocked | Pass |
| TC4 | Invalid phone input | None | Enter invalid phone → Submit | "abc123" | Validation error shown | Validation error shown, no submission made | Pass |
| TC5 | Intake form expiration | Intake form expired | Attempt to submit case | Expired form | Submission rejected | Expired intake form correctly rejected | Pass |
| TC6 | Create intake form | Coordinator exists | Create intake form | Valid requester phone | Form created successfully | Intake form created successfully in DB | Pass |
| TC7 | Prevent duplicate intake form | Active intake form exists | Attempt to create another form | Same phone | Duplicate form blocked | Duplicate intake form correctly blocked | Pass |
| TC8 | Close case | Case is open | Update status to closed | status = closed | Case closed + closed_at timestamp set | Status updated and closed_at timestamp added | Pass |
| TC9 | Reopen case | Case is closed | Update status to open | status = open | Case reopened + closed_at cleared | Case reopened and closed_at cleared correctly | Pass |
| TC10 | Invalid status update | Case exists | Update status with invalid value | "banana" | System rejects request with error | System throws "Invalid status" error | Pass |
| TC11 | Phone normalization duplicate | Existing case with normalized phone | Submit case with different format | "050-123 4567" vs "0501234567" | System detects duplicate | Duplicate correctly detected despite format difference | Pass |
| TC12 | Malformed DB data handling | DB contains corrupted data | Create new case | Null / invalid records | System does not crash | System handled malformed data without crashing | Pass |
| TC13 | Firestore failure handling | DB failure simulated | Submit case | Valid input | System shows error, no crash | Error thrown and operation safely stopped | Pass |
| TC14 | Boundary value – height | None | Enter edge value | height = 0 | Validation fails | Validation correctly rejects zero/invalid height | Pass |
| TC15 | Extreme input length | None | Enter very long strings | 10,000 char name | System rejects or handles safely | Validation blocks or safely handles long input | Pass |
| TC16 | Intake form already submitted | Intake marked submitted | Try to reuse form | Same form | System blocks reuse | Reuse attempt correctly blocked | Pass |
| TC17 | Coordinator not found | Invalid coordinator phone | Try to create case | Non-existent coordinator | System shows error | "Coordinator not found" error shown | Pass |
| TC18 | Exact expiration boundary | Form expires now | Submit at expiration time | expires_at = now | Treated as expired | System treats form as expired at boundary | Pass |
| TC19 | Volunteer assignment (single active case) | Volunteer has active case | Assign another case to same volunteer | Volunteer already assigned | System blocks assignment |  |  |
| TC20 | Volunteer recommendation system | Available volunteers exist | Request system recommendation | Different volunteers with different distances/skills | System returns best matching volunteer |  |  |
| TC21 | Multi-volunteer assignment | Case exists | Assign multiple volunteers | 2+ volunteers | All assigned successfully, visible in case |  |  |
| TC22 | Notification on case assignment | Volunteer exists | Assign case to volunteer | Valid assignment | Volunteer receives notification |  |  |
| TC23 | Feedback submission after case | Case completed | Submit feedback form | Ratings + text | Feedback saved and linked to case |  |  |
| TC24 | Prevent feedback before completion | Case not completed | Submit feedback | Valid rating | System blocks submission |  |  |
| TC25 | Backup system execution | Admin logged in | Trigger manual backup | Full backup | Backup created and stored securely |  |  |
