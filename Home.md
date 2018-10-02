# Welcome to the PinMe wiki!

<p><a href="#intro"> Introduction</a><br>
<a href="#description"> Description</a><br>
<a href="#requirements"> Requirements</a><br>
<a href="#prioritization"> Prioritization</a><br>
<a href="#diagrams"> Diagrams</a></p>

## Introduction

This wiki will first cover an in-depth description of the project's scope. Then, a list of specific requirements the project needs will be explained in detail. Finally, the priorities of each of these requirements will be assigned in order to ensure the project is completed successfully. This will provide a more solid idea of the expected flow of the development and testing phases.

### 1.1 Purpose  
PinMe is a social media app that allows users to see various types of events going on in their vicinity. This wiki contains a collection of requirements for the PinMe app to function successfully, which will provide aid in assigning priorities during the various stages of development.

### 1.2 Scope
PinMe is a map-based social media app that allows users to see local events in real time. The main feature will be the map user-interface, which will allow users to place pins using GPS. These pins will show where events are happening near the user, with examples including: study groups, social gatherings, sports meetups, food distribution, accident warnings, and other types of special events.

### 1.3 Definitions, Acronyms, and Abbreviations

### 1.4 References



## Description

## Requirements
### 3.1.1 User Interface

## Prioritization 

## Diagrams

![PinMe Sign Up page](https://imgur.com/IJf61HV.png)

Figure 1: PinMe Sign Up page

When a user first opens the PinMe app, they will be required to create an account within the app. The user will be required to provide a user name, password, and email address. Features to be added include the ability to recover a lost or forgotten password by sending an email to the user.

![PinMe Login page](https://imgur.com/RpLW3DX.png)

Figure 2: PinMe Login page

After creating an account, a returning user will be required to log in to their account in order to access the PinMe app. Features to be added include the ability to sign in using an existing Google account.

![PinMe Home page](https://imgur.com/UkjBvXw.png)

Figure 3: Home page

After logging in, the user will be sent to the Home page of the PinMe app. The Home page will show the active map with placed pins near the user's current location. From the Home page, the user can create a new pin, search for existing pins representing local events, or access the menu with additional options.

![Create a new pin](https://imgur.com/4nk2ehT.png)

Figure 4: New Pin Selected

If the user selects the "new pin" option, two additional options will pop up. The top option will create a new pin at the user's current location, and the bottom option will create a new pin on the map which will require the user to manually enter its address.

![Place a new pin on the map](https://imgur.com/ntlGfKz.png)

Figure 5: Pin placement

Upon selecting the option to place a pin on the user's location, a new red pin will show up on the map. The user will be able to move this pin to the location of their choice. The grayed pins represent other events already on the map (they are grayed out in order to emphasize which pin is being manipulated).

![Enter the pin's information after choosing a spot for it on the map](https://imgur.com/Y2yVIbf.png)

Figure 6: Customize the event's information

After the user decides where they would like the pin to be placed, a prompt will ask for custom information about the event. Required fields include the Name of the event, the Event Type (which will be used to filter events through the search function), and the Time the event will be occurring. Optional fields include adding a picture relating to the event and a longer description of the event if the Name field is not enough to describe what it is.

![Pin successfully placed](https://imgur.com/H5piG33.png)

Figure 7: The pin has been placed

After entering the required information, the event has successfully been placed where the user put it on the map.

![Search for pins in your area](https://imgur.com/dqPvB1o.png)

Figure 8: Search function

From the Home page, an event can be searched for by clicking the magnifying glass in the upper right-hand corner. The bar icon shown in the search bar in Figure 8 will allow the user to change which filters are on when searching for events relevant to their interests.

![Select an item from the menu](https://imgur.com/q0KIfu5.png)

Figure 9: Menu selection

The Menu will allow users to alter information in their profile, view and manage the pins they have created in the past, view and manage their favorite pins, change settings within the app, and log out of their account.

![](https://pdf-service-lucidchart-com.s3.amazonaws.com/308b2a49-ce70-4316-b988-e3259b17dc5e?X-Amz-Security-Token=FQoGZXIvYXdzEMf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaDP7WTonhX9ReaZpWqCK3A62PJ6n5s0%2Fi7yLQpwhDaLtamO7ywBOocyoyfPDHFy1TlFdpzLCwM9MiOXWr11z5VXiRujPRmlshj7hPlSGRa5NkgJ2PVHjZCsJqJqbHDUvwe2QJmsPEYBI%2BhNsCadcYLx9oaeyFB8pS0ErKuIExcLKR%2BjZQt%2BvaWMPgO6z4vlxebn6KiiAnWs1qaFXzHqewnQdheoBu8SmaNytzYpOY4%2FDlsuewa2rbHbgMRKCMWLHK5t5sIhinczQEpNskpPTsG8bsSbL9BjwKatmOHizu8n48uKYtLS6BdblEMWOi77eI4LlRQMkNmbGrud%2FuIxwiJcB71bSF5CuBSuY1Fpb1uqaijrpBsx5gmkXO1j%2B98iMO%2Br9IihLvVaepgL2rextoyQAbP%2BAUcMWVAn6%2Fs1MREywzXN3h9Rtt5uUaERl9QuLnKTNHeVeikZ%2FwkOZteMJUg4tJ9X7HbevN2zf95OcEaJp4kPhF5eTlOs67a2WfLJFq9ot%2BfC%2BJo6WreFEPhvLRnvHF7nT3ugvtyTM45AqIkWJ5wQHLwfK2FDqcRF2Du9NpgHOA8OFLbB9kwuUa7AtTU4eBhyNarGQov%2F%2FE3QU%3D&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20180930T221410Z&X-Amz-SignedHeaders=host&X-Amz-Expires=86400&X-Amz-Credential=ASIA5TVUEXNTPQFKUSXU%2F20180930%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=8abcb5a4712a04b968f528f7ad72fbd6db8c1652c03c617095392609b3659401)