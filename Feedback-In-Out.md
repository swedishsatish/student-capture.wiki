# Handle feedback in the system

The feedback controller provides an interface towards the browser based client for retrieving or storing information about grades and feedback files from a teacher. 

## Student receives feedback from the data layer

Given a specific course, exam and a student identification code, the feedback and grade for a student can be retrieved from the data layer. At this current point of time the controller is in a prototype state and takes arbitrary input parameters. The controller completely lacks any form of validation regarding user, course or exam.

The controller is able to retrieve a grade and meta data regarding the grading if it is present in the database. Currently a video file containing the teachers verbal feedback can be sent to the client if it is stored locally on the server.

browser -> feedbackController -> datalayerCommunicator

Further points of development are:
* Retrieve video files from the moose fs.
* Retrieve the user ID from the system (dont allow the user to manually input a user id)
* Retrieve the course code from the system (dont allow the user to manually input a course code)
* Retrieve the exam ID from the system (dont allow the user to manually input a exam ID)
* Clean input data coming in to the controller, input data is considered unsafe since its possible to manually send any package to the service. 



## Teacher stores feedback in the data layer

After the teacher has reviewed the student's submission he can choose to give feedback and/or set a grade.
### GUI - Client (browser, HTML/React)
INSERT HOW THE GUI INTERACTS WITH DATALAYER


### FeedbackController (Spring)
The client (browser) will communicate with the FeedbackController (Spring) using react and HTTP POST. The Feedback Controller will then communicate with the datalayercommuicator and other relevant parts of the system, such as LTIcommunicator. The FeedbackController will after saving the data return an message to confirm to the client if the set feedback is saved or if an error occurred using JSON .


### datalayercommunicator (Spring)
To store feedback there are two methods available in the datalayercommunicator, they are setGrade and setFeedback.

setGrade takes two objects as input: Submission and Grade which contains the following values: assignmentID, teacherID, studentID, grade, studentPublishConsent, publishStudentSubmission and returns true if the grade was successfully saved to the database.

setFeedback takes two objects as input: Submission and Grade which contains the following values: assignmentID, studentID, grade, studentPublishConsent, publishStudentSubmission and returns true if the feedback was successfully saved to the database.

The teacher can give feedback either as video, text or both.