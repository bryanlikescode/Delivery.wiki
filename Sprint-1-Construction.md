# Sprint 1 Construction Model
Sprint 1 of The Delivery App encompasses implementing a login and a profile for a user. The functionality chosen will, while providing a minimally viable system, allow us to explore application development using React Native. This page presents the Construction Model for the sprint.
***
* [Sprint 1 Inception Model](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Construction#sprint-1-construction-model)
  * [Requirements](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Construction#requirements)
    * [Backlog](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Construction#backlog)
    * [Use Case Model](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Construction#use-case-model)
    * [Actor Details](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Construction#actor-details)
  * [Analysis](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Construction#analysis)
    * [Login and View Profile Scenario](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Construction#analysis)
  * [Design](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Construction#design)
    * [Class Design](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Construction#class-design-static-structural-design)
    * [User Interface Design](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Construction#user-interface-design)
    * [Data Design](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Construction#analysis)
    * [Component and Deployment Design](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Construction#data-design)
***
## Requirements
The complete log of requirements can be found at: [The Delivery App](https://trello.com/b/W51ucftZ/the-delivery-app)
### Backlog
| Label | User Story |
| :-- | :-- |
|Login to My Account| As a shopper I want to login to my account so I can place an order.|
|View My Profile| As a driver, I want to view my profile so I can see a history of my deliveries.|

### Use Case Model
![Use Case Model](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/blob/main/Images/Use%20Case%20Model.png)
### Actor Details
| Actor | Description |
| :-- | :-- |
|Shopper | A shopper is a person who uses the app to get groceries and other goods delivered to their home.|

## Analysis
### Login and View Profile Construction Scenario
![Login and View Profile Construction Scenario](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/blob/main/Images/Construction%20Scenario%20.png)
## Design
### Class Design (Static Structural Design)
![Class Design](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/blob/main/Images/Class%20Design.png)
### User Interface Design
### Login Screen 
The startup page for Sprint 1. Note: Only the login fields and button will have functionality.
![User Interface Design](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/blob/main/Images/loginScreen.png)
### Profile Screen
![User Interface Design2](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/blob/main/Images/profileScreen.png)
### Data Design
The data for a user and the profile will be stored locally on the mobile device in an SQLite database. In later sprints, they will be loaded from a server.
![Data Design](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/blob/main/Images/Data%20Design.png)
### Component and Deployment Design (Decomposition)
![Component and Deployment Design](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/blob/main/Images/Component%20And%20Deployment%20Design.png)