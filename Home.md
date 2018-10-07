# Welcome to the PinMe wiki!

<p><a href="#1-introduction"> 1. Introduction</a><br>
<a href="#2-description"> 2. Description</a><br>
<a href="#3-requirements"> 3. Requirements</a><br>
&nbsp;&nbsp; <a href="#31-ui-requirements"> 3.1 UI Requirements</a><br>
&nbsp;&nbsp; <a href="#32-functional-requirements"> 3.2 Functional Requirements</a><br>
&nbsp;&nbsp; <a href="#33-non-functional-requirements"> 3.3 Non-Functional Requirements</a><br>
<a href="#4-prioritization"> 4. Prioritization</a><br>
<a href="#5-diagrams"> 5. Diagrams</a></p>

## 1. Introduction

This wiki will first cover an in-depth description of the project's scope. Then, a list of specific requirements the project needs will be explained in detail. Finally, the priorities of each of these requirements will be assigned in order to ensure the project is completed successfully. This will provide a more solid idea of the expected flow of the development and testing phases.

### 1.1 Purpose  
PinMe is a social media app that allows users to see various types of events going on in their vicinity. This wiki contains a collection of requirements for the PinMe app to function successfully, which will provide aid in assigning priorities during the various stages of development.

### 1.2 Scope
PinMe is a map-based social media app that allows users to see local events in real time. The main feature will be the map user-interface, which will allow users to place pins using GPS. These pins will show where events are happening near the user, with examples including: study groups, social gatherings, sports meetups, food distribution, accident warnings, and other types of special events.

### 1.3 Definitions, Acronyms, and Abbreviations
<table>
<thead>
<tr>
<th>Term</th>
<th>Definition</th>
</tr>
</thead>
<tbody>
<tr>
<td>User</td>
<td>Someone who will be interacting with the app</td>
</tr>
<tr>
<td>DESC</td>
<td>Description</td>
</tr>
<tr>
<td>RAT</td>
<td>Rational</td>
</tr>
<tr>
<td>DEP</td>
<td>Dependency</td>
</tr>
</tbody>
</table>

### 1.4 References



## 2. Description
There are four main components to the PinMe application: the client, the system, the APIs,and the database, and these items roughly interact as shown in the figure below.
![Project Components](https://imgur.com/mA6gGPX.png)
### 2.1 The Client
The client is the user interactive experience a person will see when using the PinMe app. This is the application that the user will download and use to interact with the other components, which may include other users. The client will initiate interaction with the system, and this interaction will be done through a simple, user-friendly GUI. The GUI is an essential component of the client, therefore the rest of the app will need to be built around it. The user experience is holding a higher priority at the moment than user performance; once the functionality of the GUI is solidified, performance will become the next priority. The GUI framework will be developed using React Native and one of its many kits for building animated GUIs.

### 2.2 The System
The system is the intermediary component that will control the interactions of the application with the user, the database, and the APIs that will be used. It will process the requests from the application to store user-inputted data into the Amazon RDS (used as a database), as well as any necessary interactions the application will need with the Google Maps API (used for map interactions) and the Amazon Cognito API (used for login system for user accounts). The system will always be running to process any information requests.

The system will keep track of the users currently logged in, the pins that are currently placed within the chosen radius on the map, and where the user’s location currently is. It will also contain the necessary programming to implement changes in settings that the user will specify as well.

### 2.3 The API

### 2.4 The Database
The database will store all the information needed for the accounts, the information inputted on the pins, the location of the pins (latitude and longitude), and various other settings to be implemented. There will be two types of databases: one for account information, and one for pin information. 


## 3. Requirements

### 3.1 UI Requirements
### 3.2 Functional Requirements
This section includes the requirements that specify all the fundamental actions of the software system
#### _3.2.1.1 Functional Requirement 1.1_
**ID: FR1**  
TITLE: User Registration  
DESC: A user should be able to register through the mobile application. The user must provide a user-name, email, and  password  
RAT: In order for a user to register  
DEP: none  
#### _3.2.1.2 Functional Requirement 1.2_
**ID: FR2**  
TITLE: User log-in  
DESC: Given that a user has registered, then the user should be able to log into the application. The log-in information   will be stored via Amazon Web Services and in the future the users should logged in automatically.  
RAT: In order for a user to log in  
DEP: FR1  
#### _3.2.1.3 Functional Requirement 1.3_
**ID: FR3**  
TITLE: Turn location services on  
DESC: Given that a user has logged in, then the user should have the option to turn location services on or off.  
RAT: In order for a user to turn location services on or off  
DEP: FR2  
#### _3.2.1.4 Functional Requirement 1.4_
**ID: FR4**  
TITLE: View interactive map  
DESC: Given that a user has logged in, then the first page that is shown is an interactive map. From this page users  should be able to add a pin, view a pin, select the menu, and search for events. Any nearby events should be shown on the   map for the user to select and view.  
RAT: In order for the user to view the interactive map  
DEP: FR2  
#### _3.2.1.5 Functional Requirement 1.5_
**ID: FR5**  
TITLE: Adding a pin  
DESC: Given that a user has reached the interactive map, the user should be able to pick a location and add a pin to the  interactive map. The information that can be added includes:  
* The user’s username  
* What type of pin the user wants to place  
* The start and end time of the pin. The start and end times should include a date as well as time for each to avoid any  conflicts  
* The user can choose to add a picture of the pin  
* The user can choose to add a description of the pin  

RAT: In order for a user to add a pin.  
DEP: FR4  
#### _3.2.1.6 Functional Requirement 1.6__
**ID: FR6**  
TITLE: Viewing a pin  
DESC: Given that a user has reached the interactive map, the user should be able to select a nearby pin and view  information about the pint. This information should include:  
* The username of the creator of the pin  
* The type of pin  
* The time frame when the pin starts and when the pin ends  
* If there is a picture or description of the pin, then the user should be able to view them 

RAT: In order for a user to view information about a pin.  
DEP: FR4
#### _3.2.1.7 Functional Requirement 1.7_
**ID: FR7**  
TITLE: Menu  
DESC: Given that a user has reached the interactive map, the user should be able to go to the menu. The menu should   include:
* A Profile option where the user can look or update their profile information including their name, contact info, change     password or change email  
* The user will have a favorites section where they can view their favorited pins  
* The user will be able to change the settings in the app: area radius  
 
RAT: In order for a user to access the main menu  
DEP: FR4  
#### _3.2.1.8 Functional Requirement 1.8_
**ID: FR8**  
TITLE: Search  
DESC: Given that a user has reached the interactive map, the user should be able to select a nearby pin and view  information about the pint. This information should include: 
* The username of the creator of the pin  
* The type of pin  
* The time frame when the pin starts and when the pin ends  
* If there is a picture or description of the pin, then the user should be able to view them  

RAT: In order for a user to view information about a pin.  
DEP: FR4  
#### _3.2.1.9 Functional Requirement 1.9_
**ID: FR9**  
TITLE: Picking a Location  
DESC: Given that a user has hit the add pin button, then the user should be able to enter a location either manually or   through location services. For manual entry, the user will enter a the specific address of the pin which will include:  state, city, address, and zip code.  
RAT: In order for a user to pick a location to place a pin.  
DEP: FR5  
#### _3.2.1.10 Functional Requirement 1.10_
**ID: FR10**  
TITLE: Entering pin information  
DESC: Given that a user has hit the add pin button and chosen a location, then the user should be able to enter   information about the pin that will be dropped.  
RAT: In order for a user to enter information about a pin.  
DEP: FR9  
#### _3.2.1.11 Functional Requirement 1.11_
**ID: FR11**  
TITLE: Viewing/changing profile information  
DESC: Given that a user has selected a pin to view from the interactive map, then the user should be able to.  
RAT: In order for a user to pick a location to place a pin.  
DEP: FR7    
#### _3.2.1.12 Functional Requirement 1.12_
**ID: FR12**  
TITLE: Viewing favorited pins  
DESC: Given that the user has selected the menu button, then the user should be able to view their favorited pins.  
RAT: In order for a user to view their favorited pins.  
DEP: FR7  
#### _3.2.1.13 Functional Requirement 1.13_
**ID: FR13**  
TITLE: Viewing/changing settings  
DESC: Given that the user has selected the menu button, then the user should be able to view access and change settings.   The starting app will only have the ability to change the map radius.  
RAT: In order for a user to view their favorited pins.  
DEP: FR7  
#### _3.2.1.14 Functional Requirement 1.14_
**ID: FR14**  
TITLE: Manual Search  
DESC: Given that the user has selected the search button, then user should be able to manually enter text and search for   any events that contain related text fields. Results will then be displayed based on any connections made  
RAT: In order for the user to search manually  
DEP: FR8  
#### _3.2.1.15 Functional Requirement 1.15_
**ID: FR15**  
TITLE: Filtered Search  
DESC: Given that the user has selected the search button, then user should be able to press a filter option that will  display results based on the chosen filters applied  
RAT: In order for the user to pick a filter to narrow search results  
DEP: FR8  

### 3.3 Non-functional Requirements

## 4. Prioritization

Request will be filtered in to three levels, high medium, and low. The high level will have the highest priority; will consist of bugs and issues that prevent the user from using the app.

 The medium level will have medium priority; will consist of bugs that don’t harm user interacting but harm user performance. 

Low level will have the lowest priority; will consist of individual bugs user have and features requested user. If team approve of a request feature, it could move up in priority.  

To approve of new features our team will vote on which feature would be more beneficial to PinMe.  The feature with the most votes will be class as medium level, as for the other features they will be class as low level. 


## 5. Diagrams

The following diagram shows the user case diagram created for the PinMe app. This diagram illustrates the different ways that external entities will interact with the app.

![UML](https://imgur.com/Fb3S53M.png)