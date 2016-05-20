## Introduction
This page describes the front-end part of a teacher's view of an assignment's submissions and how that part is implemented. Broadly speaking, it consists of getting all submissions for an assignment from the [[resource-layer|link]], rendering a list with all submissions and making the rows of the list (the submissions) link to teacher feedback. This view also gives the teacher information about how many submissions there are in total, how many students have withdrawn their answer and also how many students in total that are done with the assignment.

## User Guide
When a teacher navigates to one of their assignments from the side menu they are met with the following.<br>
<img src="https://github.com/student-capture/student-capture/blob/Development/img/teacherviewsubmission2.png" width="800">

Here they can see a list of all students that have made a submission to the assignment or have withdrawn their answer. Clicking on one of the students submission in the list brings the teacher to another view where they can leave feedback. That is described further [[here|Front End Leave Feedback (g6)]]. The teacher can also see some statistics about how many submissions there are, how many students have withdrawn their answer and how many in total that are done (although the placement of this in the user interface is a bit wonky in this picture since this is not the final version). 

## Developer Guide
The files that are part of this view are <br>
`TeacherViewSubmission.js`<br>
`StudentList.js`<br>

`TeacherViewSubmission` is the part that is rendered when the assignment is pressed in the left-hand side menu. It is rendered from `DynamicMenu.js`. With ajax http-requests it asks the resource-layer for all submissions and participants which it then uses to calculate assignment statistics. It also uses this data to send to `StudentList.js` as a property, which `TeacherViewSubmission` also renders. 