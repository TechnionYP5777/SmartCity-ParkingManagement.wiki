# Parse Server and Heroku environment
as described in intro page , we've decided to use Parse server and Heroku environment.

* the MongoDB also included in Heroku environment 

**5.1 add heroku to commend line**

if you want to work with Heroku environment you'll need to download the cli tool from that link:

https://devcenter.heroku.com/articles/heroku-cli

**5.2 link for Server Dashboard**

![](https://s27.postimg.org/lgv6e45qr/dashboard.png)

![](https://s23.postimg.org/ep2odpmhn/dashboard.png)

https://pm-parse-dashboard.herokuapp.com/

**5.3 API using the server**

we using parse4j library communicate with the server in our java app (also add dependency on maven)

link to parse4j github : https://github.com/thiagolocatelli/parse4j

the communication is done through 2 keys :

**appId:** parkingmanagment

**restKey:** 2139d-231cb2-738aa
