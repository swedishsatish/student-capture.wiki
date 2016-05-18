##[[Login - Frontend]]

##[[Menu - Frontend]]

##[[Hardware Test]]

##[[Create Assignment]]

##[[View Assignment]]



## [[Leave Feedback]]

# View Feedback
As a student I want to be able to view feedback and grading from the teacher.
## User Guide
In the box StudentID put 2, AssID put 1000, CourseID put 2. Then submit and you will see the feedback.
## Developer Guide

# Leave Blank
## User Guide
When leaving a blank answer a simple button was implemented and when clicked a pop up confirmation appears.  

## Developer Guide
This is made entirely with react components.
It is simply a button that when clicked sends an http post-request with ajax to an url. The data sent contains data that the user withdrew their answer. At the moment there is no data to get but the code to send the ajax http-requests is there and ready to use.

# Submit an Answer
## User Guide
To submit an answer the user should press the submit button. To be able to submit an answer the video need to follow certain restrictions. The video should be longer than the minimum time specified and the video should also not be longer than the maximum time specified for the submission. 

## Developer Guide
The submission will consist of user information, assignment information and the video itself. The video will be a blob that is created in videoRecord.js and it will be sent to the formDataBuilder inside StudentRecordVideo.js when the user has finnished the assignment. The formDataBuilder will supply the submission POST/PUT request with information. The request itself is sent inside videoRecord.js.


# Check How Long Until an Assignment Starts
## User Guide

The time and date will appear on screen. Displaying when the examination will start, with a possible countdown. The countdown will go until the assignment start and continue until the assignment ends.
## Developer Guide
The front-end part of the implementation is made simple with different React components (React being the framework used for the front-end in this project). 
This part, which is the start and end time for the exam, sends an http get-request with ajax to query for the relevant information such as what time the assignment start. It then displays the current time and how much time there is left (with the help of class Date()) on the screen.
