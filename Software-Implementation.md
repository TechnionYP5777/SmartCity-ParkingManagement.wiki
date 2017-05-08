# **3. Software Implementation**

## **3.1 Modules**
-	Map
-	Communication with Server
-	Driver GUI
-	Owner GUI

## **3.2	User Interfaces**

### **3.2.1 User Interface**

**Main screen** - The main GUI screen is the one we sees at the beginning, when uploading the system. It will shall show a two options to connect the system - registration as new driver or login as registered one.

**Login screen** - The screen that allows login to the system. In this screen there is an option to restore password in case the user will forget his.

### **3.2.2 Driver User Interface**

composed of the following screens:

**Registration screen** - This is the screen for new drivers that want to sign in to the system. We will enter the driver details: User id, email, car number and the his demand password. If the registration succeeds, the user will get approval, and the drivers details will save on the DB.

**Rent a parking slot** - This is the screen for rent a slot - the driver will be able to enter a desired destination and a range of hours, and to receive a list of relevant and free parking slots, their distance from the destination and their price. From this list he will be able to book in advance a suitable parking slot.

**Show my orders** - This is the screen that will show the driver all the future parking slots he rented.

**Rank last parking slot** - This is the screen that the driver will rank the last slot he rented. Each customer in the next connection to the system, will be able to rank the last parking place he parked in. The driver will be able to rate the parking slots from one star (the lowest) to five stars (the highest rating). When presenting specific parking details, all the ratings for the specific parking will be weighted and displayed on the screen to the potential customer. Thus, a social aspect was added to the project, and drivers were given the opportunity to influence the selection of other drivers.

### **3.2.3 Owner User Interface**

**Show graphs** - different graphs, such as distance-price graph, will be presented to the parking slot owner, in order to analyze the data and bring the profits from the parking slot to the maximum.