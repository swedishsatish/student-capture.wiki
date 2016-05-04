Lägg till din user story på formatet:

    # User story
    ## Eventuell underrubrik
    Din text.

# Get video.
**VideoOutController.java:**  

    Package: studentcapture.video.videoOut.  


This is a spring rest controller class used to get a video from the database and return it to the front end. The controller contains two methods, _getAssignmentVideo_ and _getVideoFromDB_. The class is reached via the mapping:  

    @RequestMapping(value = "/video/download")

**getAssignmentVideo():**  

This method is reached via the mapping,  

    @RequestMapping(value = "/assignment/{courseCode}/{courseId}/{assignmentId}"  

where the courseCode, courseId and assignmentId is used as parameters. 
Using those parameters the method will create a url to a specific video that is asked for and call _getVideoFromDB_ to fetch it.

**getVideoFromDB():**  
Uses the url from _getAssignmentVideo_ to get the specific video and converts it into a byte array which is then added to a _ResponseEntity_ and returned.