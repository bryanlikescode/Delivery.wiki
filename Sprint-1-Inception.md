# Sprint 1 Inception Model
Sprint 1 of the Delivery app project encompasses implementing a login for a shopper and profile viewing for a driver. The functionality chosen will, while providing a minimally viable product (MVP), allow us to explore application development using React Native; in particular, to explore using Google maps with React Native. This page presents the Elaboration Model for the sprint. This page presents the Inception Model for the sprint.

***
* [Sprint 1 Inception Model](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Inception#sprint-1-inception-model)
  * [Requirements](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Inception#requirements)
    * [Backlog](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Inception#backlog)
    * [Use Case Model](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Inception#use-case-model)
    * [Actor Details](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Inception#actor-details)
    * [Abuse Cases](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Inception#abuse-cases)
  * [Technology Plan](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Inception#technology-plan)
  * [Risk Analysis](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Inception#risk-analysis)
  * [Architecture for Sprint 1](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/wiki/Sprint-1-Inception#architecture-for-sprint-1)

***
## Requirements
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
### Abuse Cases
| Label | Abuse Case Story |
| :-- | :-- |
|Exploit a Security Misconfiguration| As a Security Prober I want to scan the Delivery App's backend including any open ports, any default passwords or accounts in order to gain access to the system.|
|Steal Data| As a hacker I want to access the database storing important information including names, addresses, drivers license etc.|
|Web Service Attack via Mobile App | As a server attacker I want to exploit a vulnerability and launch an attack on the Delivery App's backend web services.|
|Fake or Bypass Authentication| As a hacker I want to fake or bypass authentication in order to gain access to services granted to shoppers.|
|Exploit Authorization After Authentication| As a hacker I want to login to my legitimate account and escalate my privileges to gain access to administrative commands and areas.|
|Mobile App Code Tampering| As a backdoor searcher I want to gain access to the Delivery App's development code through a backdoor left by the developer in order to manipulate the code.|
## Technology Plan
The technology plan for the sprint indicates the technologies that will be employed in the sprint.
### Phone Technologies
| Technology | Experience |
| :----------------- | :---------------- |
| React Native | Small Scale | 

### Map Technologies
| Technology | Experience |
| :----------------- | :---------------- |
| Google Maps | None | 

### Application & Web Development
| Technology | Experience |
| :----------------- | :---------------- |
| Java | Moderate | 
| HTML 5 | Moderate |  
| Javascript | Moderate | 
| JQuery Mobile | Moderate | 
| Bootstrap Framework | Moderate | 

### Effort Estimate
| Screen/Report | PP Points | Notes |
| :----------------- | :---------------- | :------ |
|  Shopper to login to their account | 5 | We have experience creating login pages and storing encrypted passwords. |
| View profile and history | 3 | Creating a profile page seems relatively easy, and other than that we would only need to query a database to get a history. |

## Risk Analysis
| Risk| Mitigation |
| :----------------- | :---------------- |
| Limited experience developing mobile apps. | Review a variety of online tutorials and choose one to work through. | 
| Time for the developer to work on the project is limited due to the demands of their class schedule. | Schedule meetings over weekends to assure everyone is available and work is being completed. | 
| Inadequate testing does not cover requirements. | Review a variety of automated testing tools and choose one. | 
## Architecture for Sprint 1
![ Architecture ](https://github.com/MCS-Drury/SE-Spr2021-Team-Da-Baby/blob/main/Images/UML%20Architecture%20Diagram%20User%20Stories.png)