I have created REST APIs that provide CRUD interfaces to a MongoDB database, and a web application that uses all of these interfaces.

On the start page, the user can choose to log in or register:

![](https://github.com/beauxq/CS5551Labs/blob/master/Lab10/Documentation/lab10_start.png)

When the user registers, the user's information is put in the database.

This demonstrates the "create" interface of CRUD:

![](https://github.com/beauxq/CS5551Labs/blob/master/Lab10/Documentation/lab10_register.png)

After the user has registered, they can log in:

![](https://github.com/beauxq/CS5551Labs/blob/master/Lab10/Documentation/lab10_login.png)

After logging in, the user sees a list of all the registered users. This demonstrates the "read" interface of CRUD.

The user also sees their own profile information and has the opportunity to update it, or to delete the account.

This demonstrates the "update" and "delete" interfaces of CRUD:

![](https://github.com/beauxq/CS5551Labs/blob/master/Lab10/Documentation/lab10_home.png)

I have deployed this web application to these servers:

[Amazon AWS](http://default-environment.n24khg5ynd.us-west-2.elasticbeanstalk.com/)

[Other](http://136.63.18.225:8081/)