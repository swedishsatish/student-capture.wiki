#Video#
https://www8.cs.umu.se/~dv14iht/record/

##Record webcam#

####[WebRTC](https://webrtc.org/)
For the media recording functionality we have used WebRTC, an open framework for the web browser. 
WebRTC provides the fundamental building blocks for high-quality communications on the web. 
The WebRTC components, when implemented in a browser can be accessed using the JavaScript API. WebRTC is the only free, complete solution that enables high quality communication in the browser.

##Video playback and recording#

####HTML#

A simple HTML file with two video elements, one for showing the webcam and the other for playback of the recorded video.
Javascript in an external file. The second element plays the Blob created.

Two buttons, one for starting the recording and another for uploading it. When the upload button is pressed it calls the upload.php script.

####JS#

The JS uses getUserMedia (https://w3c.github.io/mediacapture-main/getusermedia.html) to get the webcam device and provide it for the capture video element. To record video it uses MediaRecorder (http://w3c.github.io/mediacapture-record/MediaRecorder.html)

####PHP#

Serverside code for generating a random filename and saving it in the upload folder. Also provides a list of files for the bottom half of the html-page.

#Kryptering#
##HTTPS#
To transmit video or other data between client and server HTTPS protocol should be used. HTTPS is a protocol for secure data transmission. The main purpose of HTTPS is to protect against man in the middle attacks. If HTTPS is used the program doesn't have to encrypt the data to be protected against such attacks.

##Other encryption#
If the data still needs to be encrypted here is some information about encryption.

There are two different types of encryption, symmetric and asymmetric. With symmetric encryption the data uses the same key to encrypt and decrypt data. This key will then have to be a public key stored on the server. With asymmetric encryption there is a public key open on the server and a private key for each user. The problem with asymmetric encryption is that the data encrypted has to be smaller than the key itself. This does not work well for bigger data files such as video. A solution to this problem is to encrypt the video file with symmetric encryption such as AES and the encrypt the key with asymmetric encryption such as RSA. Then the AES key kan be transmitted to the server encrypted to protect it against intruders.

###Time for encryption#
Some tests have been run to determine the time required to encrypt and decrypt files. The Test have been run with a simple implementation of AES128 encryption using a video file of 16 mb. The test was written in java using the crypto library. Time for encryption was 100-200 ms and for decryption 1400-1600 ms. 