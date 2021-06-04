# The Delivery App Risk Analysis Worksheet
### Business Goals
|ID | Business Goal | Description|
|---|--------|----------------|
| Bus-Usrs | Increase the number of people we help.  | We'd like to increase the number of impoverished, elderly, and/or at-risk people that we can serve. |
| Bus-Fin | Decrease overhead cost.  | Reduce unnecessary expenditures including: office space,  advertise on social media, automate processes, etc.|
| Bus-Mkt | Increase the area of operations.  | Work with local businesses to make partnerships and expand our reach. |

### Business Risks
|ID | Business Risk | Description|
|---|--------|----------------|
|Bus-R-1|The Delivery App fails to meet acceptance criteria. |Failure to meet acceptance criteria will affect the number of individuals we can help.|
|Bus-R-2|System changes cause unplanned interruption of The Delivery App operation.| The app will depend upon other systems, such as a map server and a remote repository of delivery data. Changes in these systems could cause the operation of the app to be interrupted for an extended period. Such interruptions could negatively impact market share, user engagement, and deliveries. |
|Bus-R-3|The Delivery App fails to work on one or more mobile platforms. | The app needs to run on a variety of popular mobile platforms. Failure to do so, could negatively affect user engagement.|
|Bus-R-4|A security weakness in the Delivery App causes app and/or supporting system failure.| Failure to secure the product would almost certainly affect market. It could also threaten the systems that the app depends upon and the networks on which those systems operate.|

### Business Risk Ratings
| ID | Business Risk | Likelihood | Impact | Severity |
|---|--------|----------------|-----|--------|
|Bus-R-1|The Delivery App fails to meet acceptance criteria.|VH|L|L|
|Bus-R-2|System changes causes unplanned interruption of Delivery App operation.|M|H|M|
|Bus-R-3|The Delivery App fails to work on one or more mobile platforms.|VH|H|H|
|Bus-R-4|A security weakness in the Delivery App causes app and/or supporting system failure.|VH|M|M|
|Legend	|			
|Very High | VH |			
|High |	H |			
|Moderate | M |		
|Low | L |			
|Very Low | VL |		
### Technical Risks
|ID|Technical Risk|Likelihood|
| -- |  ---- | -------- |
|Tech-R-1|Limited experience developing mobile apps. |VH|
|Tech-R-2|No experience accessing the GPS in a mobile app. |VH|
|Tech-R-3|Implementing offline map and GPS access is not the normal mode of map operation for a mobile app. |VH|
|Tech-R-4|Tools needed to conduct the project such as the IDE’s, Visual Studio Code, Github, Trello, Markdown, and Git are new. |H|
|Tech-R-5|Time for the developer to work on the project is limited due to the demands of their class schedule. |VH|
|Tech-R-6|Inadequate testing does not cover requirements. |M|
|Tech-R-7|The app is susceptible to cross-site scripting attack. |H|

Technical Risk Related to Business Goals
Table 7.15 page 87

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