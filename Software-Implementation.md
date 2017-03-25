**3. Software Implementation**

**3.1 Modules**
-	Dynamic Mapping
-	Manually Mapping
-	Map
-	Communication with Server
-	Management GUI

**3.2	User Interfaces**

**3.2.1 Management User Interface**

![](http://i64.tinypic.com/2cmq813.png) 

composed of the following screens:

**Opening screen** - the first screen when you open the system. it will contain the logo of the project and lead to 'Main screen' .

**Main screen** - The main GUI screen is the one we sees at the beginning. It will shall show a fixed map of the Technion parking areas. The manager would be able to click each area to make actions and get information about this specific area(changing color, show area statistics etc.).

**Registration screen** - This is the screen for new drivers that want to sign in to the system. The security management can enter the driver details: User name, first & last name, email, car & sticker details and perhaps several others later. If the registration succeeds, the management will get approval, and the drivers details will save on the DB.

**Manual Update Screen** - This is the screen for manual update of specific amount of parking slots in a specific area. 
The unit will decide if the change is temporary or permanent. If temporary - at the deadline of the change, the driver will get notification about the change, if his sticker is lower on the stickers hierarchy.

**recommendation Screen** - This is the screen for dynamic color update of the parking slots, according to statistics. Notification center sidebar will show the recommendations of color changing the system will calculates automatically. The unit can approve or reject them.

