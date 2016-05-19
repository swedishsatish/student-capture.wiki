The class RequestManager handles all outside requests before any user can upload or download a video. It checks if the user is valid and then gives a HashCode added on the URL, which is used to verify that a request has been handled when VideoInController is called. 


The HashCodeGenetor class is used to check whether the user has called requestManager before getting the URL to VideoInController. 