## User Guide

The time and date will appear on screen. Displaying when the examination will start, with a possible countdown. The countdown will go until the assignment start and continue until the assignment ends.
## Developer Guide
The front-end part of the implementation is made simple with different React components (React being the framework used for the front-end in this project). 
This part, which is the start and end time for the exam, sends an http get-request with ajax to query for the relevant information such as what time the assignment start. It then displays the current time and how much time there is left (with the help of class Date()) on the screen.
