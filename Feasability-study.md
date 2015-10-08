#Overview

The product consists of an android application with two user interfaces, one for creating questions/topics and one for creating them. A Firebase database functions as the backend-service and stores all data while the Web-application summarizes and visualizes it. The Android application will be written using Android Studio.

The database will accept and store incoming data as Json Objects. The database will also output the data that is displayed via the web-application using Firebase's FireAngular library. A limitation for the scope of this project is Firebase's maximum 100 users per connection. 

The Web-application displays the question and the timer is started. During this time interval the answers are stored in the database. When the timer runs out all answers are displayed as a cloud visualization via the Webb-app. The Web-app uses HTML, CSS, PHP and JavaScript. 
