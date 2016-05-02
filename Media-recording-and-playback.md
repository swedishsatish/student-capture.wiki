#Video#
The webpages for recording video both from student's perspective ([studentVideo.html](https://github.com/student-capture/student-capture/blob/Development/Frontend_src/studentVideo.html)) and teacher's perspective [studentVideo.html](https://github.com/student-capture/student-capture/blob/Development/Frontend_src/studentVideo.html) are on the development branch. Both pages also use their own Javascript [studentMain.js](https://github.com/student-capture/student-capture/blob/Development/Frontend_src/src/studentMain.js) and [teacherMain.js](https://github.com/student-capture/student-capture/blob/Development/Frontend_src/src/teacherMain.js).

##Record webcam#

####[WebRTC](https://webrtc.org/)
For the media recording functionality we have used WebRTC, an open framework for the web browser. 
WebRTC provides the fundamental building blocks for high-quality communications on the web. 
The WebRTC components, when implemented in a browser can be accessed using the JavaScript API. WebRTC is the only free, complete solution that enables high quality communication in the browser.

##Media format#
The default media container format that is used by WebRTC components is the WebM format. It is a free, open container format that is partially based on the Matroska container format. WebM was designed with efficiency in mind, allowing it to be used on devices with relatively low performance such as older PCs and smartphones.

The VP8/9 codecs are used for video compression, which produces a decent image quality even at relatively low bitrates and video resolutions. They are both owned by Google but uses the new BSD software license, thus requiring no royalty payments or licensing fees.

For audio compression, the container uses the Opus codec. It is also a free, open format that supports various sampling rates and bitrates. It was also designed for efficiency and simplicity, which makes encoding or decoding a lot easier on older devices with less performance at hand. Just like VP8/9, it uses the new BSD software license and requires no licensing fees of any kind. 

Support for the WebM format is relatively global, since all common web browsers have native support for it. For now, the only possible exceptions are Internet Explorer and smartphone devices using iOS, where it is supported unofficially through third-party plugins.

##Video playback and recording#

####HTML#

A simple HTML file with two video elements, one for showing the webcam and the other for playback of the recorded video.
Javascript in an external file. The second element plays the Blob created.

Two buttons, one for starting the recording and another for uploading it. When the upload button is pressed it calls the upload.php script.

####JS#

The JS uses getUserMedia (https://w3c.github.io/mediacapture-main/getusermedia.html) to get the webcam device and provide it for the capture video element. To record video it uses MediaRecorder (http://w3c.github.io/mediacapture-record/MediaRecorder.html)

####PHP#

Serverside code for generating a random filename and saving it in the upload folder. Also provides a list of files for the bottom half of the html-page.

#Encryption#
##HTTPS#
To transmit video or other data between client and server HTTPS protocol should be used. HTTPS is a protocol for secure data transmission. The main purpose of HTTPS is to protect against man in the middle attacks. If HTTPS is used the program doesn't have to encrypt the data to be protected against such attacks.

##Other encryption#
If the data still needs to be encrypted here is some information about encryption.

There are two different types of encryption, symmetric and asymmetric. With symmetric encryption the data uses the same key to encrypt and decrypt data. This key will then have to be a public key stored on the server. With asymmetric encryption there is a public key open on the server and a private key for each user. The problem with asymmetric encryption is that the data encrypted has to be smaller than the key itself. This does not work well for bigger data files such as video. A solution to this problem is to encrypt the video file with symmetric encryption such as AES and the encrypt the key with asymmetric encryption such as RSA. Then the AES key kan be transmitted to the server encrypted to protect it against intruders.

###Time for encryption#
Some tests have been run to determine the time required to encrypt and decrypt files. The Test have been run with a simple implementation of AES128 encryption using a video file of 16 mb. The test was written in java using the crypto library. Time for encryption was 100-200 ms and for decryption 1400-1600 ms. 