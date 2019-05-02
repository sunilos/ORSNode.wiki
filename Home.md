Welcome to the Online Result System Project

# Source code specifications 

[1]ORSApp.js is the starting point of this application.

You can start this application using following node command: 

c:\appfolder>node ORSApp.js

[2] system.js contains configurable parameters of application like database credentials, email server credentials etc.

[3] appRouter.js file contains url mapping accessed to only logged in users

[4] authRouter.js file contains url mapping accessed without login like sign-in, sign-up, forgot password, user registration etc.

[5] \bean folder contains bean classes that carry data across views, controllers and services.

[6] \controller folders contains REST controllers

[7] \services folder contains service class those are communicating with database.

[8] \utility folder contains utility classes for application.

[9] \public folder contains html, js, images and css files, directly accessible form browser.