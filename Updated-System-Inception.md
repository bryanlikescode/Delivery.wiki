# System Inception
The System Inception Model provides a high-level view of the Delivery App System. The model encompasses the initial requirements model, risk analysis, technology plan, security assessment, and architecture for the system.

**The Delivery App System Inception**

* [System Requirements](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Updated-System-Inception#system-requirements)
   * [Product Users](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Updated-System-Inception#product-users)
   * [Backlog](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Updated-System-Inception#backlog)
   * [Use Case Diagram](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Updated-System-Inception#use-case-diagram)
* [Technology Plan](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Updated-System-Inception#technology-plan)

# System Requirements

## Product Users
| Users | Description |
| :-- | :-- |
|Shopper| A shopper is a person who uses the app to get groceries and other goods delivered to their home.|
|Driver| A driver is a volunteer using the app to deliver groceries and other goods to disadvantaged community members.|
|Store| A store is a retailer using the app to connect with a wider base of consumers.|
|Administrator| An administrator is the person who oversees that the app is working smoothly and resolves issues.|

## Backlog
[User Stories - Trello](https://trello.com/b/W51ucftZ/the-delivery-app)

## Use Case Diagram
![Use Case Diagram](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/blob/main/Images/Updated%20-%20Delivery%20App%20Diagram.png)

# Technology Plan
### Phone App Technologies 
| Technology | Experience |
| :----------------- | :---------------- |
| iOS | Tutorial |
| Android | None | 
| Cordova | None | 
| Flutter | None | 
| React Native | Small Scale | 

### Map Technologies
| Technology | Experience |
| :----------------- | :---------------- |
| Google Maps | None | 
| Microsoft Bing Maps | None | 
| OpenLayers | None | 
| OpenStreetMap | None | 

### Application & Web Development
| Technology | Experience |
| :----------------- | :---------------- |
| Java | Moderate | 
| Swift | Tutorial | 
| HTML 5 | Moderate |  
| Javascript | Moderate | 
| JQuery Mobile | Moderate | 
| Bootstrap Framework | Moderate | 
| Iconic Framework | None | 

### Web Server Scripting
| Technology | Experience |
| :----------------- | :---------------- |
| PHP | None | 
| Node.js | Moderate | 

--- 


### Experience Rating Scale

|Rating Value | Description |
| :----------------- | :---------------- |
|None | No experience using the technology.|
|Tutorial |	Have worked through tutorials on the technology or have used the technology in a class.|
|Small Scale | Have completed a project for a class using the technology or completed a small program on your own to learn the technology.|
|Moderate | Have used the technology in more than one class or have used it in some job.|
|Extensive | Have used the technology extensively on a job.|


## Risk Analysis
Click [here](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/System-Inception-Risk-Analysis-Worksheet) to view the full analysis worksheet.
### Business Goals
|ID | Business Goal | Description|
|---|--------|----------------|
| Bus-Usrs | Increase the number of people we help.  | We'd like to increase the number of impoverished, elderly, and/or at-risk people that we can serve. |
| Bus-Fin | Decrease overhead cost.  | Reduce unnecessary expenditures including: office space,  advertise on social media, automate processes, etc.|
| Bus-Mkt | Increase the area of operations.  | Work with local businesses to make partnerships and expand our reach. |

### Technical Risk Severity
|ID|Technical Risk|Bus-Usrs|Bus-Fin|Bus-Mkt|
| - | --- | ---- | -------- | -------- |
|Tech-R-1|Limited experience developing mobile apps.|VH|-|H|
|Tech-R-2|No experience accessing the GPS in mobile app.|VH|-|-|
|Tech-R-3|Implementing offline map and GPS access is not the normal mode of map operation for a mobile app.|H|-|-|
|Tech-R-4|Tools needed to conduct the project such as the IDE's, Visual Studio Code, Github, Trello, Markdown, and Git are new.	|L|L|L|
|Tech-R-5|Time for developer to work on the project is limited due to demands of their class schedule. |M|VH|M|
|Tech-R-6|Inadequate testing does not cover the requirements. |L|-|-|
|Tech-R-7|The app is susceptible to cross-site scripting attacks. |M|-|M|

### Risk Mitigation Plan
|ID|Technical Risk| Mitigation |
| -- |  ---- | -------- |
|Tech-R-1|Limited experience developing mobile apps. | Review a variety of online tutorials and choose one to work through. |
|Tech-R-2|No experience accessing the GPS in a mobile app. | Review a variety of online tutorials and choose one to work through.|
|Tech-R-3|Implementing offline map and GPS access is not the normal mode of map operation for a mobile app. |Review a variety of online tutorials and choose one to work through.|
|Tech-R-4|Tools needed to conduct the project such as the IDE’s, Visual Studio Code, Github, Trello, Markdown, and Git are new. |Work with team members and tutorials to learn how to use tools. |
|Tech-R-5|Time for the developer to work on the project is limited due to the demands of their class schedule. | Schedule meetings over weekends to assure everyone is available and work is being completed. |
|Tech-R-6|Inadequate testing does not cover requirements. | Review a variety of automated testing tools and choose one.|
|Tech-R-7|The app is susceptible to cross-site scripting attack. | Follow the OWASP guidelines and other security protocols. |

# Effort Estimate
|Screen/Report | Complexity | Obj. Points | Notes |
| :----------- | ---------- | -------------- | :---- |
| Verify Driver ID | Medium | 2 | Store is able to verify the identification of the driver picking up the order.  |
| Identify Delivery Order | Simple | 1 | Store is able to identify delivery orders. |
| Communicate with Customer | Medium | 2 | Store has a communication channel with the customer, so they can provide feedback |
| View My Profile | Medium | 2 | Every user has a profile. |
| Realtime Tracking of Delivery | Medium | 2 | Shopper can view where their delivery is at all times.|
| Verify Driver Qualifications | Medium | 2 | Administrator is able to verify the driver’s qualifications.|
| Request a Pickup | Simple | 1 | A shopper is able to request a pickup. |
| Facilitate communication | Medium | 2 | Administrator is able to facilitate communication between the driver and shopper. |
| Login to My Account | Simple | 1 | All users are able to login to their account. |
| Manage Schedules | Medium | 2 | Administrator is able to manage the schedule of orders. |
| View My Schedule | Simple | 1 | Driver is able to view their schedule of orders.|
| Screen Total |  | 18 | Total object points for the screens. |
| 3GL Components |  | 18 | Total object points for the screens. |
|Map Components | 2@10 |20 | Map interaction & delivery data management. |
|Standalone GPS Mode | 1 | 10 | Component to manage map and data in standalone GPS mode. |
|Server Components | 2@10 | 20 | Server-side scripts for managing mobile interactions & map data. |
|3GL Total | | 50 | Total object points for the 3GL Modules. | 
|Total Object Points | | 68 | Total object points for The Project. | 

## Effort Estimate
Assumptions
* Productivity (PROD)
  * PROD estimate is nominal (13)
  * Justification: experience with some technologies in the technology plan, moderate learning curve for the team
* No code reuse is anticipated so Adjusted Effort = Nominal Effort(NOP) = 68 object points
* Effort Estimate in person months (PM)
  * Effort(PM) = 68/13 = 5.2 person months
* Effort in Calendar Schedule
  * Project Manager @ 11 hours per week
  * Team Manager @ 11 hours per week
  * Technical Leader @ 11 hours per week
  * Tool Master @ 11 hours per week
  * 160 hours (40 x 4) per month on the project
  * 5.2  months - (160 hours/person month x 5.2 person month)/ 160 hours/month

## Initial Architecture
![Initial Architecture Diagram](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/blob/main/Images/UML%20Architecture%20Diagram.png)