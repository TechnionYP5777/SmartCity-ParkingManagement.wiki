# The Data Model
## Intro
In this wiki page we will discuss about our project **data model** as you can see below:
[![Capture.png](https://s28.postimg.org/d2get1jwt/Capture.png)](https://postimg.org/image/gytqp14w9/)

## The System Classes
For this project we will implement classes that will be using the Parse Classes.
Those classes will be used to implement the system, those classes are:
### Map Location
* **lat** will have the value of the latitude of a location.
* **lon** will have the value of the latitude of a location.

### LoginManager
* **user** will have the User that loged in the system, for the loging in the system will check in the database if the user exists, and will save all of his values in this object.

### DBMember
All of the Parse Classes are extending the Class so they will have the specific ParseObject that they are using
* **parseObject** its an object of type ParseObject, with this kind of object you can save values of Parse Classes from the database and modifies the object in the table.
* **objectId** the ID of the tables row which the parseObject is pointing to.  

### Parking Areas
* **parkingAreas**

### Management
* **users**
* **parkingSlots**
* **parkingAreas**

## The Parse Classes
For this project we are using the Parse server to contain our database, in the server we created tables that are being used as classes in the project.
Those classes are using each other in order in various of ways as we explain here:
### User
* **name** The name of the user
* **password** The password of the user
* **phoneNumber** The phone number of the user, maybe be use to send notifications to the user
* **carNumber** The serial number of the users car will use to identify the user
* **email** The email of the users, will use to communicate with the user
* **sticker** The type of sticker of the user, will determine where can he park
* **currentParking** Saves the parking slot of a user if he parked

### Parking Slot
* ****
* ****

### Parking Area
* ****
* ****

### Destination
* ****
* ****
