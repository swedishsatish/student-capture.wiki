## Introduction
This part of the program is responsible for letting teachers leave feedback to specific students.  
The data that is being sent throughout this component is handled by different layers. The information is retrieved by the front-end, and is later sent to a resource layer where it can be retrieved by the rest of the program. 
  


## User Guide
When a teacher is leaving feedback for a student they can select grade, if the student has passed, if the submission is to be shared with other students, and comments about the submission. After pressing the submit button a confirmation button will appear where the teacher needs to confirm the given feedback.

## Developer Guide
To see the files that handles feedback given to a student from a teacher see:
`SubmitButton.js`  
  `BackButton.js`
<br/>
  `CommentBox.js`
<br/>
  `PassCheckBox.js`
<br/>
  `PermissionCheckBox.js`
<br/>
  `DropDown.js`
<br/>
  `RenderHandle.js`

All these components are essential for teachers to leave feedback. RenderHandle is used to render all components regarding a teachers feedback. The components are rendered in prioritizing order, see `RenderHandle.js`

RenderHandle is called when a teacher clicks on a specific student, when this is done the teacher is able to leave feedback to the selected student. 

Example when RenderHandle is called, see image: BILD HÄR

The components that are used are: a text field, represented by the file `CommentBox.js` and is used by the teacher to leave a comment regarding the students assignment. A check box used by the teacher to determine if a student has passed the specific assignment or not is represented by the file `PassCheckBox`. A drop down menu that contains the different grades that can be given to student, such as U(failure), O(missing criteria), K(comment), G(Pass) is represented by the file `DropDown.js`. The teacher can also select if the graded submission will be shared to other students, this is handled with a checkbox, the file representing this functionality is `PermissionCheckBox.js`

The teacher also has the possibility to record a feedback video to the student. All of the information that is mentioned above are later sent to a resource layer that handles the data that has been sent to it. 
This is done when a teacher clicks the submit button. After a teacher clicks the submit button a confirmation window appears that lets the teacher confirm the feedback that is about to be sent away. When the confirmation window has been answered the teacher is sent back to the list containing all students. 


`teacherFeedback.html`

This is the html file, it defins the css files and the javascript files that are used. Inside its body is a container which is rendered by React. 

`submissionGUI.css`

The css files that is used. 

Things left to implement: 
Sent data to the spring component FeedbackController. 
Change the pop up window that appears when a teacher clicks the submit button.


