# Welcome to the PinMe wiki!

<p><a href="#intro"> 1. Introduction</a><br>
<a href="#description"> 2. Description</a><br>
<a href="#requirements"> 3. Requirements</a><br>
&nbsp;&nbsp; <a href="#ui-req"> 3.1 UI Requirements</a><br>
&nbsp;&nbsp; <a href="#functional-req"> 3.2 Functional Requirements</a><br>
&nbsp;&nbsp; <a href="#nonfunctional-req"> 3.3 Non-Functional Requirements</a><br>
<a href="#prioritization"> 4. Prioritization</a><br>
<a href="#diagrams"> 5. Diagrams</a></p>

## 1. Introduction

This wiki will first cover an in-depth description of the project's scope. Then, a list of specific requirements the project needs will be explained in detail. Finally, the priorities of each of these requirements will be assigned in order to ensure the project is completed successfully. This will provide a more solid idea of the expected flow of the development and testing phases.

### 1.1 Purpose  
PinMe is a social media app that allows users to see various types of events going on in their vicinity. This wiki contains a collection of requirements for the PinMe app to function successfully, which will provide aid in assigning priorities during the various stages of development.

### 1.2 Scope
PinMe is a map-based social media app that allows users to see local events in real time. The main feature will be the map user-interface, which will allow users to place pins using GPS. These pins will show where events are happening near the user, with examples including: study groups, social gatherings, sports meetups, food distribution, accident warnings, and other types of special events.

### 1.3 Definitions, Acronyms, and Abbreviations

### 1.4 References



## 2. Description

## 3. Requirements
### 3.1.1 User Interface

Figure 1: PinMe Sign Up page

When a user first opens the PinMe app, they will be required to create an account within the app. The user will be required to provide a user name, password, and email address. Features to be added include the ability to recover a lost or forgotten password by sending an email to the user.

![PinMe Sign Up page](https://imgur.com/IJf61HV.png)

Figure 2: PinMe Login page

After creating an account, a returning user will be required to log in to their account in order to access the PinMe app. Features to be added include the ability to sign in using an existing Google account.

![PinMe Login page](https://imgur.com/RpLW3DX.png)

Figure 3: Home page

After logging in, the user will be sent to the Home page of the PinMe app. The Home page will show the active map with placed pins near the user's current location. From the Home page, the user can create a new pin, search for existing pins representing local events, or access the menu with additional options.

![PinMe Home page](https://imgur.com/UkjBvXw.png)

Figure 4: New Pin Selected

If the user selects the "new pin" option, two additional options will pop up. The top option will create a new pin at the user's current location, and the bottom option will create a new pin on the map which will require the user to manually enter its address.

![Create a new pin](https://imgur.com/4nk2ehT.png)

Figure 5: Pin placement

Upon selecting the option to place a pin on the user's location, a new red pin will show up on the map. The user will be able to move this pin to the location of their choice. The grayed pins represent other events already on the map (they are grayed out in order to emphasize which pin is being manipulated).

![Place a new pin on the map](https://imgur.com/ntlGfKz.png)

Figure 6: Customize the event's information

After the user decides where they would like the pin to be placed, a prompt will ask for custom information about the event. Required fields include the Name of the event, the Event Type (which will be used to filter events through the search function), and the Time the event will be occurring. Optional fields include adding a picture relating to the event and a longer description of the event if the Name field is not enough to describe what it is.

![Enter the pin's information after choosing a spot for it on the map](https://imgur.com/Y2yVIbf.png)

Figure 7: The pin has been placed

After entering the required information, the event has successfully been placed where the user put it on the map.

![Pin successfully placed](https://imgur.com/H5piG33.png)

Figure 8: Search function

From the Home page, an event can be searched for by clicking the magnifying glass in the upper right-hand corner. The bar icon shown in the search bar in Figure 8 will allow the user to change which filters are on when searching for events relevant to their interests.

![Search for pins in your area](https://imgur.com/dqPvB1o.png)

Figure 9: Menu selection

The Menu will allow users to alter information in their profile, view and manage the pins they have created in the past, view and manage their favorite pins, change settings within the app, and log out of their account.

![Select an item from the menu](https://imgur.com/q0KIfu5.png)

## 4. Prioritization 

## 5. Diagrams

The following diagram shows the user case diagram created for the PinMe app. This diagram illustrates the different ways that external entities will interact with the app.

![UML](https://imgur.com/Fb3S53M.png)