**1. Introduction**

**1.1. General Project Description**

The parking system we use today, weather in the Technion or outside, is messy, and old. In the technion, it’s also complex and not user (or driver) friendly. This leads to frustration on both sides - the management (Technion security) and users (drivers).
We will present a solution that will try to solve this problem from a different perspective, using known economic tools that can better help serve this goal.

The current system, is built on hierarchy, where each parking slot has a color, and each car has a sticker, representing a color. A car can only park on slots where the car’s sticker color is same or higher in the hierarchy from the slot’s color.

The solution we present, will base on a strategy that claims that a slot is worth the amount of money people will agree to pay for.
Meaning, every parking slot will have an hourly renting price from the one hand, and  meta-data such as (distance from destiny, reviews and ranking…) from the other.
A driver, would be able to book a parking slot in advance, leading to resolve the need of parking slot searching. The driver would be able to leave feedback on the parking slot, based on his\hers experience (was it free at time? was it accessible? is there a big tree above? and so on).


We will focus on **two different user types**:
* Driver- The owner of a vehicle registered to the system. The driver will be able to enter a desired destination and a range of hours, and to receive a list of relevant and free parking slots, their distance from the destination and their price. From this list he will be able to book in advance a suitable parking slot.
* Owner - Owner of a specific parking slot or a parking area, that rents his parking slot. In the first stage, we will focus on the Technion as the sole owner of all the parking slots. In the future, we will be able to expand the model to a number of parking slots owners. As an example, every parking area in the Technion has a different owner. 

**Our main goals -**
* Given the destination chosen by the driver, showing the optimal parking slots for him, their distance from the target and their price
* A specific parking slot reservation can be made by the driver
* A price-distance graph will be presented to the parking slot owner, in order to analyze the data and bring the profits from the parking slot to the maximum.

**A number of emphases -**
* We want to give a special effect to the central parking slots - each parking slot will get a rank. You can refer to the rank as defined on the sticker hierarchy at the Technion which be explained below. The higher the parking’s sticker color in the hierarchy, meaning this parking slot is more desirable and closer to central areas. Therefore, she will get higher rank. According to this level will determine the basic price of the slot.
* We want to give the parking distance from the destination a special effect - when a driver chooses a destination, in order to maximize profit for parking slots owners and encourage the driver to pay more for nearby parking, in addition to the basic price determined by the rank, we will add a factor of the distance - the smaller the distance between the parking slot and the destination, the driver will pay more, and vice versa.
* We want to give a special effect to the drivers past experiences - each customer in the next connection to the system, will be able to rank the last parking place he parked in. The driver will be able to rate the parking slots from one star (the lowest) to five stars (the highest rating). When presenting specific parking details, all the ratings for the specific parking will be weighted and displayed on the screen to the potential customer. Thus, a social aspect was added to the project, and drivers were given the opportunity to influence the selection of other drivers.

**1.2 Programming Environment**

The system will be written in Java under the Java standard Eclipse workspace 8 Neon IDE. We use GitHub to manage and coordinate large groups of people writing code. In addition, we will use Eclipse Plugin Spartanizer in order to maintain equal level of programming.
Server Environment - currently, after consulting with experienced people , we decided to work with Parse server. https://parse.com/ Because Parse is an open source server ,we need environment to run it we chose Heroku Heroku: https://devcenter.heroku.com/articles/deploying-a-parse-server-to-heroku

  
