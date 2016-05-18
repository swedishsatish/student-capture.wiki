# VideoInController

VideoInController is used to receive a video and information about the video from the client, check whether the user uploading the video is a valid user in the system and send the video and the information to DatalayerCommunicator. DatalayerCommunicator is the class that is responsible for directly uploading the video to the file system and storing the information about the video to the database.  
  
There are three different types of video to be uploaded:  
1)	An assignment video, which is a video uploaded by a teacher to be answered by the students.  
2)	A submission video, which is an individual student’s answer to the assignment.  
3)	A feedback video, which is a video with feedback from the teacher to a specific student.  
  
We have temporarily only implemented the submition video. The assignment and feedback video will be implemented in the near future.  
  
UPDATE: The different types of video are implemented now in the program.
  
VideoInController uses the Spring framework to receive a request from the client about uploading the video. The parameters needed are:  
     - id 		-> used to check whether the user is valid or not.  
     - userID 		-> the ID of the user that is uploading the video.  
     - videoType 	-> the video type: assignment, submition or feedback.  
     - video		-> the actual video file.  
  
The parameters needed for assignment (besides the ones mentioned above) are:  
     - title            -> the title of the video.  
     - startDate        -> the start date of the assignment.  
     - endDate          -> the end date of the assignment.  
     - minTime          -> the minimum length of the future submission videos.  
     - maxTime          -> the maximum length of the future submission videos.  
     - published        -> whether the assignment is published or not.  
  
The parameters needed for the submission (besides the ones mentioned above) are:  
     - courseID         -> the ID of the course.  
     - assignmentID     -> the ID of the assignment.  
     - studentID        -> the ID of the student.  
  
The parameters needed for the submission (besides the ones mentioned above) are:  
     - feedbackText     -> the text that the teacher sends as feedback.  
     - assignmentID     -> the ID of the assignment.  
     - studentID        -> the ID of the student.  
  
VideoInController then tests whether the user is valid and sends the video as a HTTP POST request. This request is received by DatalayerCommunicator which handles the insertion in database and storage of the file. As soon as the operation is done, DatalayerCommunicator sends a response which indicates that everything went well. This response is in turn returned to the client by VideoInController.

# VideoOutController

The video out controller manages the callable functions for streaming a video from the server --> user web browser.
Certain parameters has to be passed as a URL value as for now. At this time, only assignment video streaming are implemented but the full feature shall not be too far away (read this or next week). The parameters that shall be passed in the URL are the following /{courseCode}/{courseId}/{assignmentId} and will then be parsed as path variables by the method.

Spring method that receives the HTTP GET request.

Method name: getAssignmentVideo()

Return value: ResponseEntity InputStreamResource
    
    - assignmentID 	-> the ID of the assignment.  
    - courseID 		-> the ID of the course.  
    - courseCode 	-> the code of the course.  

Further details about the method can be found in the class with the java doc comments.

The method will return an InputStreamResource with the type "video/webm" and the browser will automatically start the playback from the stream if HTML 5 is available, which it should be to the audience/users of this software. 

#RequestManager

The class Request manager handles all outside requests before any user can upload or download a video. It will check if the user is a valid user  by requesting LTI(not implemented yet). The request manager responds to a request by returning an url that the user can continue the communication and send/receive videos. Each url is used with a hash code, which is used to verify that a request has been handled when VideoInController is called.

Parameters used to the request manager is 

    - assignmentID 	-> the ID of the assignment.  
    - courseID 		-> the ID of the course.  
    - userId 	    -> the ID of the user.  

#HashCodeGenerator

The HashCodeGenetor class is used to check whether the user has called requestManager before getting the URL to VideoInController. The complexity of the algorithm is to be extended.
