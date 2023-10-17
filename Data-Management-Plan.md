
# Database Management Plan for Blood Bank System using IOS:  

**Data Summary: ** 

The key fields needed for Blood Bank System using IOS are:  
* Donor Information - name, donor_id, bloodType, birth_date, lastDonationDate  
* BloodUnit details - unitID, serialNumber, volume, collectionDate, expirationDate, bloodType  
* Request/Acceptor details - requestID, requestDate, status, bloodType, volume, urgency, hospital  
* Transfusion details - transfusionID, date, hospital  

**Entity-Relation Diagram:**  
![Screenshot (96)(2)](https://github.com/S562695/GDP_Team5/assets/123758623/897535ba-be7e-471a-a74a-c99e2cbeb930)

**Data Security:**  
* Authenticated logins are required for staff and users accessing the system.  
* Encryption of sensitive personal donor information.  
* Access controls to allow only authorized staff to view and modify data.  
* Audit trail of modifications and access logs.(GDP-2)  

**A mapping of functional requirements to data storage:**  
* Donor registration maps to donor entity information.  
* Donor registration maps to bloodUnit information. 
* Request/Acceptor/Customer information maps to transfusion entity information. 
* Transfusion entity information maps to request entity information. 
* Transfusion entity information maps to bloodUnit entity information. 

**Database:**
[database_sample.xlsx](https://github.com/S562695/GDP_Team5/files/12924051/database_sample.xlsx)
