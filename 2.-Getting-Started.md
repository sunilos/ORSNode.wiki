# Setup project 

**Close repository using **

`>git clone https://github.com/sunilos/ORSNode.git`

It will checkout all files into ORSNode folder in your work space  

**Install dependencies** 

Project file [package.json](https://github.com/sunilos/ORSNode/blob/master/package.json) contains project dependencies. 

Installed project dependencies using following command:

`>npm install`

**Start Application**

Start your application using following command 

`>node ORSApp`

It will starts application at  'http://localhost:8080'. You try this url at your browser.

# Project folder structure 
1. `\bean: `contains bean classes that carry data across views, controllers and services. Beans are representing database model
1. '\services:'  contains services classes which contains methods for business operations and communicate with database.
1. `\controller` contains classes which contains REST API.
1. `\utility` contains utility classes for application.
1. `\public` contains html, js, images and css files, directly accessible form browser. It contains Angular JS files.
1. `node_module` contains dependency modules.

Root folder of application contains following files:

1. `system.js` contains configurable parameters of application like database credentials, email server credentials etc.
1. `appRouter.js` file contains url mapping accessed to only logged in users
1. `authRouter.js` file contains url mapping accessed without login like sign-in, sign-up, forgot password, user registration etc.
1. `package.json` contains dependent modules 


 

  


