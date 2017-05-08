# The Data Model
## Intro
In this wiki page we will discuss about our project **data model** as you can see below:
[![data models.jpg](https://s13.postimg.org/5zjplh4c7/data_models.jpg)](https://postimg.org/image/dsaddgab7/)

## The System Classes
For this project we will implement classes that will be using the Parse Classes.
Those classes will be used to implement the system, those classes are:
### Map Location
* **lat** will have the value of the latitude of a location.
* **lon** will have the value of the latitude of a location.

### DBMember
All of the Parse Classes are extending the Class so they will have the specific ParseObject that they are using.
This class will manage all DB tables actions- add, remove, update, get ect.
Note - those actions are running on the background, in order to improve performance.

### Validation
This class validates arguments of all the system classes.

## The Parse Classes
for this project we are using the parse server as database of our data, in the server we created tables that are being used as classes in the project.
Those classes are using each other in order in various of ways as we explain here:
### Driver
* **id** the id of the user
* **password** the password of the user
* **carId** the serial number of the users car will use to identify the user
* **email** the email of the driver, will use to communicate with the user

### Parking Areas
* **parkingAreas** contains a set of the parking areas that are within the Technion, will be used for managing the system.

### Parking Area
* **color** each parking area has a specific color that determine the centrality of the slot.
* **areaId** will be used as identifier of the area.
* **parkingSlots** contains a set of the parking slots that are within the area, will be used for managing the area.

### Parking Slot
* **name** the slot's name. Should be a unique value.
* **status** this can be either free, taken or unavailable according to the availability of the slot.
* **color** each parking slot has a specific color that determine the centrality of the slot.
* **location** an object of type mapLocation which hold the location of the slot for the navigation.
* **endTime** stores a Date when the slot will change is status.

### Order
* **id** the order's id. Should be a unique value.
* **driverId** the driver id which rent the slot.
* **date** date of rental.
* **hour** hour of rental.
* **slotId** the slot's name.
