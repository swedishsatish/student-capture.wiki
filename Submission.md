##Overview
The submission resource is used for storing and retrieving the students' submissions. When a student sends their submission or when a teacher grades the submission it uses this resource.

The submission is represented in the service layer as a java object. In the datalayer the submission is constructed by meta information contained in the database tables whilst the actual data (the video and text files) are stored in the file system.

The submission is composed of a number of identifiers such as the student's ID and the grader's ID as well as the student's answer to the examination question in form of a video file.

##API




