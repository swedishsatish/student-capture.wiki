## User Guide
When a student navigates to an assignment (Video Playback) and clicks the
'Start Assignment' button, the assignment video starts playing without
ability to pause or rewind (can be circumvented right now for development
purposes by right-click -> Show Controls). When the video finishes, a countdown
starts, after which the student can [submit an answer](#submit-an-answer).

If the teacher clicks “TEACHER VIEW ASSIGNMENT” in the menu the user sees a list of student submitions for an assignment. When clicking a student in the table a feedback component is rendered.

## Developer Guide
**viewAssignment.js** contains a AssignmentView-component that handles all the rendering of different smaller belonging components. A video element is used to display a teachers video, and the source is (supposed) to be the  assignment video corresponding to the assignment. This is fetched by sending http-get request to Spring backend and returned as a json-object. When the video has finished playing a countdown component is created and appears and replaces the video. when countdown ends, a recording component is supposed to appear, and the user can start recording.

For the racher view the table is loaded with a request to get users that submited an assignment. At the moment the users are coded in a static object of the same format as the dynamic content would be.
