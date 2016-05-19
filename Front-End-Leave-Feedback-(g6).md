## Introduction
This part of the program is responsible for letting teachers leave feedback to specific students.  
The data that is being sent throughout this component is handled by different layers. The information is retrieved by the front-end, and is later sent to a resource layer where it can be retrieved by the rest of the program. 

## User Guide
When a teacher is leaving feedback for a student they can select grade, if the student has passed, if the submission is to be shared with other students, and comments about the submission. After pressing the submit button a confirmation button will appear where the teacher needs to confirm the given feedback.

As a teacher: 
To record a feedback video press the Record button to start the recording. If you want to stop the recording, press the stop button. 
To leave a comment regarding a students submission fill in the comment box. 
Choose the grade for the specific student by using the dropdown menu to the right of the comment box. 
To select if a student has passed the submission or not, check/uncheck the checkbox (Passed!) to the right of the comment box. 
To select if the current submission will be shared with other students, check/uncheck the (Share!)checkbox.

To submit the changes, click the Submit button.
After you press submit a confirmation window appears that lets you confirm the grade that you are about to give. 
Click Save, to save the grading and go back to the list containing all the students.
Click Cancel to go back to the grading page.   
To go back to the previous page click the back button.  

![](http://i.imgur.com/Th8Gj9d.png?1)
Confirmation window. 
![](http://i.imgur.com/9vuMZib.png?1)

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

Example when RenderHandle is called, see image: ![Teacher clicking on a specific student. ](http://i.imgur.com/NZsYJpg.png?1)
The components that are used are: a text field, represented by the file `CommentBox.js` and is used by the teacher to leave a comment regarding the students assignment. A check box used by the teacher to determine if a student has passed the specific assignment or not is represented by the file `PassCheckBox`. A drop down menu that contains the different grades that can be given to student, such as U(failure), O(missing criteria), K(comment), G(Pass) is represented by the file `DropDown.js`. The teacher can also select if the graded submission will be shared to other students, this is handled with a checkbox, the file representing this functionality is `PermissionCheckBox.js`

The teacher also has the possibility to record a feedback video to the student. All of the information that is mentioned above are later sent to a resource layer that handles the data that has been sent to it. 
This is done when a teacher clicks the submit button. After a teacher clicks the submit button a confirmation window appears that lets the teacher confirm the feedback that is about to be sent away. When the confirmation window has been answered the teacher is sent back to the list containing all students. 

`submissionGUI.css`

The css files that is used. 

Things left to implement: Get correct data from resource layer, since most data is hard-coded at the moment.
This has to be done so that a previous grading is shown if a teacher wants to edit a students submission feedback. 
 



