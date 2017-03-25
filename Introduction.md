**1. Introduction**

**1.1. General Project Description**

Our project is a dynamic management system of parking inside the Technion. On each parking slot will be placed a sensor detection that will update in real time the status of the parking time. Each parking state will be composed of: color, location and status (available or busy). The  client of this system will be the Security Department of the Technion.
Security Department of the Technion aims to maximize the occupancy of the parking spaces along the clock by dynamic distribution of the parking areas according to various stickers. The system will analyze difference statistics on the data of users and will optimize the distribution of the parking areas by colors. In this case, the user receive notification about updates and recommendations about parking usage from the systam. The unit can approve or reject the offer.
In addition, the Security Department will get the option to manually update the classification to colors of a specific amount of parking slots in a demand parking area. The user can watch the distribution of parking slots on an area by their status and color.  
The Security Department will maintain all drivers in the Technion, and classified them according to their sticker color. Those users will get notification when their parking slot is about to change while their sticker does not have a permission after that change.

All the system's data will be stored in a single, shared database. The server will provide real data to the various interfaces according to their needs. Moreover, the server will be update by the various clients in real time.

**1.2 Programming Environment**

The system will be written in Java under the Java standard Eclipse workspace 8 Neon IDE. We use GitHub to manage and coordinate large groups of people writing code. In addition, we will use Eclipse Plugin Spartanizer in order to maintain equal level of programming.
Server Environment - currently, after consulting with experienced people , we decided to work with Parse server. https://parse.com/ Because Parse is an open source server ,we need environment to run it we chose Heroku Heroku: https://devcenter.heroku.com/articles/deploying-a-parse-server-to-heroku

  
