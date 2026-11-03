# System requirements

Built from our [user requirements](user-requirements.md).

## Requirements overview

**System**

- Attachment handling
- Filtering / collating similar complaints

**Complaints**

- Create
- Edit
- Withdraw
- View / track
- Respond (staff)

**Storage**

- Stored for up to 6 years
- Some data stored for future complaints
- Sensitive data

## Software specification

### Features of the system (functional requirements)

- Input information and the complaint
- Admin staff can look at the complaints
- Updating a separate page that contains the complaints, for admin staff

### Constraints of the system (non-functional requirements)

- Storing the data in a database or repository
- Sorting through the complaints
- Sorting by most recently added
- Filtering by course
- Searching for a specific student's complaint
- Hiding complaints from other students to keep them confidential

## Detailed system requirements

### Submit a complaint

- Student fills in course, description and evidence
- Course must be one the student is enrolled on
- System gives the complaint an ID, date and status
- System sends it to the right Course Leader
- Student gets a confirmation email

### Track complaints

> "Students should be able to see details of raised complaints and the responses at each stage."

- **User:** Student
- **Action:** View the progress of their current complaint, so they can track it
- **Concepts:** The student can go onto the application and look at the status of their complaint.
- **Valid scenario:** The student looks at their complaint and sees whether it's being investigated.
- **Invalid scenario:** The student looks at the complaint and sees nothing for a long period.
- **Context:** In the real world, the student should be able to go into the application and view the complaint.

### Edit or withdraw a complaint

> "No, complaints are just sent to the cloud, but you should be able to. Complaints are only dealt with in simple ways (resolved / not)."

- **User:** Student
- **Action:** Go to their complaint and edit it, or withdraw it
- **Concepts:** The student can open the existing complaint, or withdraw it.
- **Valid scenario:** The student opens the complaint and edits or withdraws it.
- **Invalid scenario:** The complaint does not change, or is not withdrawn.
- **Context:** If a student wants to edit or withdraw their complaint, they should be able to click a button and do it easily.

### Attach evidence

> "Yes, attachments can be made of any relevant files."

- **User:** Student
- **Action:** Attach an external file to an existing complaint as additional evidence
- **Concepts:** When the student opens the complaint, they get an option to attach an external file.
- **Valid scenario:** The file attaches to the complaint, and the complaint team can open it.
- **Invalid scenario:** The file does not attach, or the complaint team can't open it.
- **Context:** This would be difficult to implement, but should work by storing the file somewhere it can be added to and opened from elsewhere.
