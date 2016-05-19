## User Guide
When a teacher is leaving feedback for a student they can select grade, if the student has passed, if the submission is to be shared with other students, and comments about the submission. After pressing the submit button a confirmation button will appear where the teacher needs to confirm the given feedback.

## Developer Guide
To see the files that handles feedback given to a student from a teacher see:
`SubmitButton.js`  
  `BubmitButton.js`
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


The components that are used are: a text field, used by the teacher to leave a comment regarding the students assignment. A check box used by the teacher to determine if a student has passed the specific assignment or not. A drop down menu that contains the different grades that can be given to student, such as U(failure), O(missing criteria), K(comment), G(Pass).

The teacher also has the possibility to record a feedback video to the student. All of the information that is mentioned above are later sent to the spring component FeedbackController that handles the data that has been sent to it. 
This is done when a teacher clicks the submit button.(This feature is not yet implemented).
After a teacher clicks the submit button a confirmation window appears that lets the teacher confirm the feedback that is about to be sent away.

`teacherFeedback.html`

This is the html file, it defins the css files and the javascript files that are used. Inside its body is a container which is rendered by React. 

`submissionGUI.css`

The css files that is used. 

Things left to implement: 
Sent data to the spring component FeedbackController. 
Change the pop up window that appears when a teacher clicks the submit button.


