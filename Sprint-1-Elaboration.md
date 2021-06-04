# Sprint 1 Elaboration Model
Sprint 1 of The Delivery App encompasses implementing a login and a profile for a user. The functionality chosen will, while providing a minimally viable system, allow us to explore application development using React Native. This page presents the Elaboration Model for the sprint.
***
* [Sprint 1 Inception Model](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Elaboration#sprint-1-inception-model)
  * [Requirements](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Elaboration#backlog)
    * [Backlog](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Inception#backlog)
    * [Use Case Model](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Elaboration#use-case-model)
    * [Actor Details](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Elaboration#actor-details)
  * [Requirements Analysis](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Elaboration#requirements-analysis)
    * [Login to Account Story](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Elaboration#login-to-account-story)
    * [View Profile Story](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Elaboration#view-profile-story)
      * [Object Analysis](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Elaboration#object-analysis)
  * [Design](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Elaboration#design)
    * [Elaboration Class Diagram](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Elaboration#elaboration-class-diagram)
    * [Elaboration Architecture](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Elaboration#elaboration-architecture)
  * [Sprint 1 Acceptance Plan](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Elaboration#sprint-1-acceptance-plan)
    * [Functionality Tested](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Elaboration#functionality-tested)
    * [Testing Methodology](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Elaboration#testing-methodology)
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

## Requirements Analysis
### Login to Account Story &  View Profile Story
***
For sprint 1, we will deal only with logging in shoppers. The functionality to login all users will be implemented in later sprints.
***
#### Object Analysis
![Object Analysis](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/blob/main/Images/sprint1%20object%20analysis.png)

## Design
### Elaboration Class Diagram
![Use Case Model](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/blob/main/Images/Elaboration%20Class%20Diagram.png)
### Elaboration Architecture
![Elaboration Architecture](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/blob/main/Images/Elaboration%20Architecture.png)
# Sprint 1 Acceptance Plan
## Functionality Tested
View Profile after logging in Case

After the completion of Sprint 1 the following functionality of the view Profile after logging in Case will be implemented:

* Authenticating Shopper's login details.
* After a Shopper logs in, they get back a token with the correct data.
* Confirm Shopper's data match the profile data.
* A Shopper is able to view their profile.
* A Shopper is only authorized for their profile.

## Testing Methodology
An alpha test will be conducted by the developers to verify that each of the functionalities listed are implemented. For purposes of the test, there will be a testing profile. The developers will verify that the login button and the profile icon go to the correct endpoints. The developers will verify that when logging in a token is returned with the correct data when valid login details are provided. Furthermore, when viewing a profile only the profile associated with the token's data is accessible. 