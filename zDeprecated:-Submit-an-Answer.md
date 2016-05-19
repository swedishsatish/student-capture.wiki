## User Guide
To submit an answer the user should press the submit button. To be able to submit an answer the video need to follow certain restrictions. The video should be longer than the minimum time specified and the video should also not be longer than the maximum time specified for the submission. 

## Developer Guide
The submission will consist of user information, assignment information and the video itself. The video will be a blob that is created in videoRecord.js and it will be sent to the formDataBuilder inside StudentRecordVideo.js when the user has finnished the assignment. The formDataBuilder will supply the submission POST/PUT request with information. The request itself is sent inside videoRecord.js.