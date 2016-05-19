## Filesystem
    5DV151 (Course code)
    |--VT16 (Course ID char)
    |  |--assignment01 (assignment id integer)
    |  |  |--assignment.avi
    |  |--assignment02 (assignment id)
    |  |  |--assignment.avi
    |  |--student22 (students id number)
    |  |  |--submitted01 (answers for student to assignment 01)
    |  |  |  |--ans.avi
    |  |  |  |--feedback.avi
    |  |  |  |--feedback.txt
    |  |  |--submitted02
    |  |  |  |--ans.avi
    |  |--student23 (students id number)
    |  |  |--submitted02 
    |  |  |  |--ans.avi
    |  |  |  |--feedback.avi
    |  |  |  |--feedback.txt

The database should know very little or nothing about the filesystem,
thus we have created a tree structure that is based on information that the database
holds. 

From the table "course", there should exist a column that holds the course code,
this will act as our root folder name for the course on the filesystem. 

Within the course code folder there should exist subdirectories that represent 
which term the course is at, we call this courseID that exist in table "course". This folder will contain the material for that course 
at that term. 

Inside course ID we have two different types of folders, namely a student folder and an assignment folder.
the name for the student folder should include the students id from table submission, respectively as for the assignment folder. 

Every assignment folder should contain one assignment. And every student folder should have one folder for every
assignment, called "submitted" combined with assignment id for every submission they do for an assignment. This folder contains 
answer from student and if any feedback from the teacher. 


Please note that we need to add some modification, in order to follow this structure names literally. But the basics are implemented. 

### FileSystemInterface
FileSystemInterface is the java class used for fetching and storing information in the filesystem.

**Path:** /student-capture/src/main/java/studentcapture/datalayer/filesystem/FilesystemInterface.java.



    public FileInputStream getAssignmentVideo(String courseCode,String courseId,String assignmentId)
Method gets the video for an assignment (video created by teacher)


    public FileInputStream getStudentVideo(String courseCode, String courseID,String assignmentID, String userID)
Method gets the student video


    public FileInputStream getAssignmentDescription(String courseCode, String courseId, String assignmentId)
Method returns assignment description

    public boolean storeFeedbackText(String courseCode, String courseId,String assignmentId, String userId)
Method stores feedback teachers (in text) for a students submission   

    public boolean storeFeedbackVideo(String courseCode, String courseId,String assignmentId, String userId)
Method stores teachers feedback (a video) for a students submission           

    public int getVideoFileSize(String courseCode, String courseId,String assignmentId, String userId))
Method returns video file size