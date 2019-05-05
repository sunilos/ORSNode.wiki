Application follows MVC architecture 

MVC is an architecture which separates an application's code implementation into three components Model, View, and Controller.  Each component contains different application logic. 

The application logic can be categorized into five categories 

1. Presentation Logic: This is the set of control statements that decide look and feel of an application’s user interface. It is also called View Logic.  JSP pages and Swing/AWT Frame classes represent view logics.
1. Control Logic: This is the set of control statements that decide navigation of user interface falls under this category. It will conditionally decide which next page will be displayed to User. These are also known as navigation logic.
1. Business Logic: This is the set of control statements that perform business operations. Operation such as fund transfer, change password, book order, and payment are the examples of business operations.
1. Data Access Logic: This is the set of control statements which perform database manipulation are called Data Access Logic.  JDBC or SQL calls to manipulate data into the database are called data access logic.
1. Integration Logic: This is the set of control statements that integrate application with another applications or servers.  For example SMS server, FTP server, Email server integration code is part of these logic.
Above logic are distributed into three MVC components.  View contains presentation logics, Controller has navigation logics, and Model  has rest all logics.

![Application Architecture ](https://sites.google.com/site/rayssitespictures/node/NodeJSProject5-MVC.jpg?attredirects=0)