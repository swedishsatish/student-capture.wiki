## User Guide
When a student navigates to an assignment through the menu, they get to a
front page for the assignment with some basic info, e.g. when the assignment
is open and some info about which topic the assignment will cover.

After clicking the 'Start assignment' button, a modal overlay covers the screen
to prevent accidentally clicking on anything other than the designated 'Submit'
or 'Withdraw' buttons. Here the assignment video starts playing automatically,
without ability to pause or rewind. When the video finishes, a summary of the
question is shown and a countdown starts, after which the student is automatically
recorded and can then [submit an answer](submit-an-answer) or withdraw the answer.

When a teacher navigates to an assignment through the menu, they see a list of
student submissions for that assignment. When clicking a student in the table a
feedback component is rendered.

## Developer Guide
**viewAssignment.js** contains a AssignmentContent-component that handles all the rendering of different smaller belonging components. A video element is used to display a teachers video, and the source is the assignment video corresponding to the assignment. This is fetched by sending http-get request to Spring backend and returned as a json-object. When the video has finished playing, a countdown component appears and when it ends, the recording component is activated, and the user can start recording.

For the teacher view the table is loaded with a request to get users that submited an assignment. At the moment the users are coded in a static object of the same format as the dynamic content would be.
