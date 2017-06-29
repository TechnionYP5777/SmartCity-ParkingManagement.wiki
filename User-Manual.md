============================================================

[![ComingSoon-construction-300x183.jpg](https://s23.postimg.org/3qywyby2j/Coming_Soon-construction-300x183.jpg)](https://postimg.org/image/5vj9zezp3/)

============================================================

For a full extended guide in Hebrew click here
**//TODO: add link**

==================================================================

## Downloading & Installing
In the project's main github page, there is a link to a jar file containing our project:
https://github.com/TechnionYP5777/SmartCity-ParkingManagement/blob/master/ParkingManagment.jar

If you don't have Java Runtime Environment installed on your computer, you should install it from here:
https://java.com/download/.

For more detailed instructions click [here](Installation-Instruction)

## Running and Operation
After the download is finished, there is no need to install the program, only open it (using doubleclick or right click->open):

<img alt=open file src="https://github.com/TechnionYP5777/SmartCity-ParkingManagement/blob/master/UserManual/img/openFile.png" width="600">

Then, the main screen should appear:

<p align="center"><img src="https://s9.postimg.org/i9t8l6uv3/main_Screen.png"  height="400" width="300" ></p>

On this screen, you have three options:
1. Register as a new user
2. Login as an existing user
3. Restore password to existing user

Let's discuss each option...
========================================================================

### 1. Registration
For new users who have not previously signed up for the system, we'll display the registration process -

<p align="center"><img src="https://s8.postimg.org/7qv9h2kj9/register_Link.png" height="400" width="300"></p>

By pressing the **REGISTER** button, the following screen will open:

<p align="center"><img src="https://s21.postimg.org/tcarq814n/registeration_Screen.png" height="400" width="300"></p>

This screen should fill in the user details fully.

Note - When you enter invalid data, you will receive an error message.


<p align="center"><img src="https://s13.postimg.org/j27ib8ibb/resiter_Invalid_Param.png" height="400" width="300"></p>

For your comfort, a few highlights:

• The ID field will receive a valid ID only, ie 9 digits.

• The required email address must be valid.

• The required vehicle number must contain 7 digits.

• The requested password must contain at least 6 characters.


When completing the form, press the **CREATE NEW ACCOUNT** button to continue using the system.

<p align="center"><img src="https://s3.postimg.org/jxobgnwlv/send_Form.png" height="400" width="300"></p>

Upon completion of the registration, a confirmation e-mail will be sent to the e-mail address confirming that the system 
has received -

<p align="center"><img src="https://s12.postimg.org/7v8c1qby5/registration_Confirm.png" height="400" width="300"></p>

Note - sending the email takes a few minutes.


At the same time, you will be taken directly to the main user screen.

### 2. Login
For an existing user, who was previously register, we'll how to log in-

The main form shown is actually the login form. Enter the ID and password used when the user registered.

By pressing the **LOG IN** button, the details will be checked and compared to the data in the system -

<p align="center"><img src="https://s2.postimg.org/4p1l0dua1/login_Link.png" height="400" width="300"></p>

If the connection succeeds, it will be transferred directly to the main user screen.

If the details do not match a registered customer, you will receive the following error message -

<p align="center"><img src="https://s1.postimg.org/lp5spccgv/login_Invalid_Param.png" height="400" width="300"></p>


### 3. Restore password
If a registered user forgets his password, he can click on the **Forget your password** link -

<p align="center"><img src="https://s17.postimg.org/gssbif7nj/restorelink.png" height="400" width="300"></p>

And directly will be transferred to the next screen -

<p align="center"><img src="https://s10.postimg.org/vvmdi2xvt/retrieve_Pass_Link.png" height="400" width="300"></p>

When filling out an ID an email address entered in the registration form, the password will be sent to the user directly to his email address.

<p align="center"><img src="https://s24.postimg.org/m8vot50id/retrieve_Confirm.png" height="400" width="300"></p>

Please note that sending the email takes a few minutes.

===========================================================

We will now display the system capabilities

===========================================================

### User Main Screen

<p align="center"><img src="https://s15.postimg.org/jld9dttp7/user_Main_Screen.png" height="400" width="500"></p>

As you can see, the main user screen is divided into two main parts:

1. Future parking reservations

2. Past parking reservations

Each order will contain its details - the parking ID, date and range of time of the rental, and the price of an order.

At any given moment, the user can click the **Log Out** button to disconnect from the system.

We will now display the different options available to a registered user -

### 1. Rent parking slot

<p align="center"><img src="https://s18.postimg.org/3mm4hhypl/new_Order_Link.png" height="400" width="500"></p>

When you click the **New order** button, the next screen will open-

<p align="center"><img src="https://s9.postimg.org/6mklemt5b/new_Order_Screen.png" height="400" width="500"></p>

Create an order in the following steps:

1. Select a destination from the list of destinations

2. Select a date and range of time

3. Click Search

4. Select a specific parking from the list
5. Click Order selected parking slot to finish

First, we select a destination by choosing between the different destinations in the bar -

<p align="center"><img src="https://s21.postimg.org/pvv1e6xpj/destination_Bar.png" height="400" width="500"></p>
Note that as a default "Student House" is the destination.

After filling in the required details - date and range of time, click the **Update map** button

<p align="center"><img src="https://s21.postimg.org/cp9gbss1z/new_Order_With_Param.png" height="400" width="500"></p>

The list of available parking spaces will then be displayed, and for each such parking, its price will be calculated, the distance from the chosen destination and the rating from users who have used this parking slot in the past.
By clicking each table column, we can sort the parking slots by the criterion the column represents.

On the map, red pins will be displayed to mark the location of the various parking spaces shown in the list. With an entry mark, we can see that its pin color will change to green to show the location of the specific parking selected on the map.

Note: You can zoom by using a double click on a particular area of the map or alternatively by the mouse wheel.

After selecting the desired parking space, and his marked, press the **Order selected parking slot** button to finish the order.
If the order has been accepted - we will return to the main user screen and the order will enter the orders list. In addition, a confirmation email will be sent to the email address entered in the customer details.

<p align="center"><img src="https://s13.postimg.org/4sbpb2con/insert_New_Order.png" height="400" width="500"></p>

If there is a problem with the order - a message will be displayed indicating an error in the order process, and the user will be returned to the order creation screen to select another parking from the list.

A number of emphases:

• The **Refresh map** button returns the focus of the map to its main one

• An order will be made in a quarter of an hour, so the times will be rounded to the nearest quarter of hour to the desired start or end time.

• When choosing an hour, choose between AM and PM, ie between morning and evening.

• In the time selection, select the hours and minutes separately - we will have to switch between the two by clicking on the right part of the shown time (for the minutes update) and on the left part (for the hour update).

• User rating is the weighting of all user ratings received on that particular parking slot. The rating ranges from 0-5 so that rating 0 means that the parking has not yet been ranked by any user. Remember that 5 is the highest rating.

### 2. Cancel exist order

We can cancel a certain parking reservation, which is on a future date and time (ie one of the orders listed in the upper Orders table).
If we mark the entry of the relevant order to cancel, and click the **Cancel selected order** button, the record will be deleted from the customer's orders table, and the customer will not be charged.

<p align="center"><img src="https://s9.postimg.org/bd7hditu7/cancel_Order_Link.png" height="400" width="500"></p>

Important note - A parking order can not be canceled if less than 4 hours are left to its start time.

### 3. Rate past slot
When connecting, it will be checked whether there is a previous parking order that the customer has not yet rated.

If so, after verifying user data, it will appear a screen requesting a rating for that specific parking location.

The user will be able to rate parking between 1 and 5 stars when:

1-Very Bad

2-Bad

3-Okay

4-Good

5-Very Good

Note - the rightest star value is 5. An appropriate message will be displayed in the star selection.

<p align="center"><img src="https://s21.postimg.org/dr61bfd13/image.png" height="300" width="500"></p>

By clicking the **Submit** button, the rating will be sent to the system, which will weight it with all the ratings of this parking to a weighted score, and the system will redirect the user to the main user screen.

<p align="center"><img src="https://s16.postimg.org/6eb89guth/image.png" height="300" width="500"></p>

By clicking the **No Thanks** button, the rating screen will close, and the program will move to the main client screen. 
Note that the user will not be able to retry and re-rank this parking space. 

**Note** that we have given the user the ability to make an order on a past date in order to present the user with this capability of the system.

### 4. View price-distance graph