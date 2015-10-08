#Overview

The product will consist of an android application with two user interfaces, one where the questions/topics are displayed and one where the questions/topics are created, a Firebase database as a backend-service to store the data and a Web-application to summarize and visualize data.

The user interface in the Android application will be used for the creation of questions/topics will be used to create and send data to Firebase. The user interface for the displaying of questions/topics will be used to create and send data to Firebase. The Android application will be written in Android Studio.

Firebase database will accept and keep incoming data from the android application with use of JSON objects. The database will provide the input to be visualized in the web-application.
Firebase is limited by excepting 100 user-connections under one session.
After receiving every new question the data with previous results will be cleaned up.

Web-application is responsible to show the questions and to dynamically show and visualize the answers from the  android application. Web-app will be written using HTML, CSS, PHP and JavaScript. 
Web-application is retrieving data from Firebase by using JavaScript/Angular.js
