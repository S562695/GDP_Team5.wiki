# Data Management Plan (Iteration – 2):

**Data Summary**  
The key data entities needed are:
* Donor: name, contact info, blood type, medical report
* Patient: name, contact info, blood type needed, medical report
* Request: blood type, quantity, urgency, status
* Appointment: date, time, location
* Notification: message, recipient
* Inventory: blood type, quantity, expiration, storage

**ER Diagram**
![Blank diagram](https://github.com/S562695/GDP_Team5/assets/123758623/17570616-9db2-4cdb-901d-035062f14f32)

**Data Security**
* Encryption of sensitive donor/patient health data.
* Access controls restrict data modification abilities.
* Authentication is required for all user and admin access.

**Requirements Mapping**
* Donor profile relates to donor account management.
* Patient profile relates to patient account management.
* Requests tied to patient blood needs and donor matching.
* Appointments used for donation scheduling.
* Notifications link to app alerts and reminders.
* Inventory tracks overall blood bank supply.