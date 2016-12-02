**Abstract**

**1. Introduction**

**1.1. General Project Description**
 
"SmartParking" is a dynamic management system of parking inside the Technion. On each parking slot will be placed a sensor detection that will update in real time the status of the parking time.
Each parking state will be composed of: color, location and status (available or busy).
The two main clients will be the drivers and Security Department of the Technion.

Given the location and driver information, the software will provide location of the nearest available parking for him. The parking will be updated in real time in case there is a better parking available for the user. The software will display a map of the Technion with the mapping of parking slots and will give the drivers directions the towards the selected parking. In addition, each driver will be able to communicate with other drivers within the Technion.

Security Department of the Technion aims to maximize the occupancy of the parking spaces 
along the clock by dynamic distribution of the parking areas according to various stickers. 
The system will analyze difference statistics on the data of users and will optimize the distribution of the parking areas. 

All the system's data will be stored in a single, shared database. The system would be consisting of two separate clients: drivers and Security Department of the Technion. There will be two difference interfaces for each client type. The server will provide real data to the various interfaces according to their needs. Moreover, the server will be update by the various clients in real time.  

**1.2	Programming Environment**

The system will be written in Java under the Java standard Eclipse workspace 8 Neon IDE. We use GitHub to manage and coordinate large groups of people writing code.
In addition, we will use Eclipse Plugin Spartanizer in order to maintain equal level of programming. 

*****What is the environment for the server?! *****


**2. Basic System Functionalities**

**3. Software Implementation**
**3.1 Modules**
-	Navigation 
-	Dynamic Mapping
-	Manually Mapping
-	  Map
-	Communication with Server
-	Communication between Drivers
-	Sensors
-	Driver GUI
-	Management GUI

**3.2	Top-Level View**
 
**3.3 Main Menu**

**3.3.1 Driver User Interface **

  ![](http://i66.tinypic.com/2s7id11.png)

composed of the following screens: 
* Login screen - The screen will contain two 'Edit Text' lines to enter the username and the password of the driver.
There will also be two buttons: 
   One for the login, after entering the username & password.
   The second  for the 'forgot password?' option
here is a demo of our idea to this screen: 

![](http://i67.tinypic.com/52md89.png)


**3.3.2 Features**

**3.3.3 Management User Interface**
![](http://i64.tinypic.com/2cmq813.png) 


**4. References**
•	Papers and links

