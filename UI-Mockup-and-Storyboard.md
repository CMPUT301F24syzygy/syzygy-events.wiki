# Activities

Our app comprises of three different activities: Entrant, Organizer, and Admin. A user can navigate between these activities by clicking on their profile icon in the top right corner. Each activity will be given a unique icon (The user profile for Entrant, the facility profile for Organizer, and a user for Admin), the button to access the menu will change to the active activity's icon.

<img width="351" alt="Screen Shot 2024-10-15 at 3 12 01 PM" src="https://github.com/user-attachments/assets/955752d0-5461-4c8d-a649-c1798c075676">


In the presented menu, user will only see the activities that are available to them. Of default, all users can see the Entrant activity. Users can then create a facility (using the option in the menu) to get access to the Organizer activity. Additionally, users with hardcoded admin privileges will get access to the Admin activity.

|Only Entrant|Only Entrant and Organizer|Only Entrant and Admin|All Activities|
|--|--|--|--|
|<img width="353" alt="1 z-changeacc" src="https://github.com/user-attachments/assets/955752d0-5461-4c8d-a649-c1798c075676">|<img width="350" alt="c" src="https://github.com/user-attachments/assets/4901b3d0-62f6-481e-b071-2844f14bce6b">|<img width="351" alt="Screen Shot 2024-10-15 at 3 12 01 PM" src="https://github.com/user-attachments/assets/bd6cb231-a925-4b11-857c-36adc5f384df">|<img width="351" alt="Screen Shot 2024-10-15 at 3 12 01 PM" src="https://github.com/user-attachments/assets/5200f4ec-41f0-48ae-a1d6-e425245d808f">|

## Gaining Permissions

### Entrant

To access the entrant activity, the user just needs to create an account. Any user with an account will have access to each tab within the Entrant activity under the users name.

### Organization

To access the organization activity, the user must create a facility. To do this the user must click on their profile in the top right and then click on `Add Facility`. This will direct the user to the Create Facility tab.

<img width="353" alt="1 z-changeacc" src="https://github.com/user-attachments/assets/955752d0-5461-4c8d-a649-c1798c075676">
<img width="350" alt="a" src="https://github.com/user-attachments/assets/36bcacd0-af19-42c8-b0df-31d1b8d31d9c">

Upon filling out the fields and clicking save, the user will be directed to the [Organization Facility Profile](#facility-profile). Their activity menu will then have the organization activity available under the facility's name.

<img width="350" alt="c" src="https://github.com/user-attachments/assets/4901b3d0-62f6-481e-b071-2844f14bce6b">

### Admin

To access the admin activity, the user must be given admin privileges by modifying the database directly. Once modified, the Admin activity will appear in the activity menu.

# Navigation Bar

Each activity contains multiple different tabs which can be cycled through using the navigation bar at the bottom. These tabs will give access to different features available to that user category. The different tabs can be selected by tapping on the respective icon within the navigation bar or swiping left/right on the screen (this will transfer you to next icon in that direction cycling to the other beginning/end if there are no more icons). The navigation bar is present on every view that the user can navigate to excluding the Signup page on initialization and the Create Facility page.

## Entrant

|<img width="353" alt="1 a-signup" src="https://github.com/user-attachments/assets/dafb429c-959d-45df-b0ce-725a31cee210">|
|:--:|
|<h3>User Profile</h3><p>The user icon navigates to the user profile. Alongside the user's contact information and profile picture, this tab contains the ability for the user to edit their profile and profile image</p><img width="351" alt="1 b-profiletab" src="https://github.com/user-attachments/assets/208e0a95-2270-4ef5-b26d-e13a27110272">|
|<h3>My Events</h3><p>The calendar icon navigates to the user's current events. This list displays all events that to which the user is enrolled, invited, or on the waitlist. Each list item will navigate the user to the respective event profile. </p><img width="355" alt="1 o-myevents" src="https://github.com/user-attachments/assets/59e65cba-0b5c-4929-9b53-7fefc71ed3c8"><img width="350" alt="1 j-eventwaitlist" src="https://github.com/user-attachments/assets/745093cb-29e7-48dd-9265-a5454597726f">|
|<h3>Camera</h3><p>The QR icon navigates to a camera which can be used to scan QR codes. Upon scanning a QR, the user is directed to the event profile</p><img width="352" alt="1 d-qrtab" src="https://github.com/user-attachments/assets/1b1562fe-6f40-4158-bbbd-0414f7b72083"><img width="353" alt="1 e-event" src="https://github.com/user-attachments/assets/1d110b41-3546-49e0-811b-26dda54b4a87">|
|<h3>Notifications</h3><p>The mail icon navigates to a list of all notifications sent to the user's account. Each notification is identified by the profile image of who or what sent the message, the date the message was sent, and the text on the message. The list will be ordered by sent time with each list item navigating to a full view of the notification on tap.</p><img width="353" alt="1 m-notifications" src="https://github.com/user-attachments/assets/38a3b732-a770-4504-b748-14300c6bf442"><img width="357" alt="1 n-notifica open" src="https://github.com/user-attachments/assets/79b7da78-44c9-4791-a1b3-fcf759f2da48">|

## Organizer

|<img width="353" alt="1 a-signup" src="https://github.com/user-attachments/assets/0831e701-72cb-4255-8f37-7bc68ba84611">|
|:--:|
|<h3>Facility Profile</h3><p>The user icon navigates to the Facility Profile. Alongside the facility's location and information, this tab contains the ability for the user to edit the profile and profile image</p><img width="349" alt="b" src="https://github.com/user-attachments/assets/c3651057-c4dd-4450-b6b0-ef6b274ec188"><img width="348" alt="d" src="https://github.com/user-attachments/assets/968544a6-1afd-477a-a13b-a49fa2812598">|
|<h3>Facility Events</h3><p>The calendar icon navigates to the facility's events. This list displays all events that were created under this facility. Each list item will navigate the user to the respective event profile which contains all associated users and buttons to invite/remove/notify users.</p><img width="357" alt="e" src="https://github.com/user-attachments/assets/b35b3556-8a7e-44e9-b6c0-16405ed38acc"><img width="354" alt="g" src="https://github.com/user-attachments/assets/122971d5-cecc-4d7a-9e5f-187d55316503"><img width="352" alt="f" src="https://github.com/user-attachments/assets/c718cac4-0395-463c-9103-0661a575e336">|
|<h3>Create Event</h3><p>The plus icon to the Create Event tab. This allows the user to create a new event under the facility</p><img width="358" alt="y" src="https://github.com/user-attachments/assets/73038ca3-dc2f-491e-aa0b-72a475c46cec">|

## Admin

|<img width="351" alt="1 b-profiletab" src="https://github.com/user-attachments/assets/ef443c33-73b0-4346-9f67-2d415b21427d">|
|:--:|
|<h3>Events<h3><p>The calendar icon navigates to all defined events in the database. Each list item will navigate the user to the respective event profile which contains a way to navigate to the corresponding facility and delete either. This list is ordered alphabetically and can be filtered by text like.</p><img width="353" alt="Screen Shot 2024-10-15 at 3 28 53 PM" src="https://github.com/user-attachments/assets/e492b97b-9a85-45f7-b9bf-3a07ab231202"><img width="352" alt="Screen Shot 2024-10-15 at 3 33 42 PM" src="https://github.com/user-attachments/assets/1019a810-38f4-4c42-a9f9-9b5c23849774">|
|<h3>Profiles<h3><p>The group icon navigates to all defined user profiles in the database. Each list item will navigate the user to the respective user profile which contains a method to delete the profile. This list is ordered alphabetically and can be filtered by text like.</p><img width="352" alt="Screen Shot 2024-10-15 at 3 25 26 PM" src="https://github.com/user-attachments/assets/27432e1b-f8e3-49f7-8030-be2d816b4bc9"><img width="350" alt="Screen Shot 2024-10-15 at 3 25 43 PM" src="https://github.com/user-attachments/assets/fc4abd6d-2939-4f7f-af83-7f500485d205">|
|<h3>Images<h3><p>The photo icon navigates to all defined images in the database. This list contains all profile icons for users and facilities along with all poster images for events. Each list item will display the location of the image (the user/facility/event icon and name) and on tap will display the image and a button to delete the image. This list is ordered alphabetically and can be filtered by text like.</p><img width="350" alt="Screen Shot 2024-10-15 at 3 14 41 PM" src="https://github.com/user-attachments/assets/9dfe4d10-caa4-4303-8a39-debb556fde16"><img width="349" alt="Screen Shot 2024-10-15 at 3 15 38 PM" src="https://github.com/user-attachments/assets/052b1f92-9a70-4699-b607-7657edbb50f8">|

# Generic UI Behaviours 

## Opening the App

When opening the app, the database will be querried for an account with a matching device ID. If found the, user will be brought to the [Entrant User Profile](#user-profile) and be signed into that account for the duration of the app.

<img width="351" alt="1 b-profiletab" src="https://github.com/user-attachments/assets/22f9b823-71ac-454e-903c-447aac99f1a4">

If there is no associated account, the user will be brought to a signup page. This page includes all fields to create a new account. The user cannot navigate to any other page until they have created an account. 

<img width="353" alt="1 a-signup" src="https://github.com/user-attachments/assets/9f4f11d8-7a4e-402a-b5fd-3a38adea325f">

Once signed-up, the user will be directed to the [Entrant User Profile](#user-profile) where they can then navigate to other activities and tabs.

## Back Button

All views, excluding those that can be directly navigated to from the [navigation bar](#tabs), will contain a back button in the top left corner. This button will redirect the user to the previous view that they were on before they reached the current view. The back button will not undo any changes (including removing a user from an event or deleting a profile) but it will not save any unsaved changes (including modifying a profile without hitting the save button at the bottom).

## Database

All changes will be automatically applied to the database. For changes that need to be saved (like profile editing or creation), the database will be updated upon save. All items (events, facilities, images, notifications, user profiles) will be updated automatically when the database is modified and all changes will be reflected on the app immediately; all lists of items will automatically reflect the changes too. In the case of overlapping modifications (e.g. a user open the Edit Profile tab, the profile is then changed in the database, then the user saves their changes on the tab), the modification which occurs last will be taken.

# User Stories

## User

### 01.01.01

### 01.01.02

<img width="1452" alt="Screen Shot 2024-10-15 at 2 41 55 PM" src="https://github.com/user-attachments/assets/5db08bf4-e15d-463f-a6cb-a0188fe6c6dc">

### 01.02.01

### 01.02.02

### 01.03.01

### 01.03.02

### 01.03.03

<img width="1448" alt="Screen Shot 2024-10-15 at 2 41 41 PM" src="https://github.com/user-attachments/assets/91ab73cb-3e65-4f8f-b570-ba315de491ed">

### 01.04.01

### 01.04.02

<img width="1449" alt="Screen Shot 2024-10-15 at 2 41 32 PM" src="https://github.com/user-attachments/assets/92666d97-9076-4058-a841-f0f4dc3e35cf">

### 01.04.03

<img width="1452" alt="Screen Shot 2024-10-15 at 2 41 17 PM" src="https://github.com/user-attachments/assets/85eeff63-79ba-4eeb-b5f5-5b5cab47dd28">

### 01.05.01

<img width="1447" alt="Screen Shot 2024-10-15 at 2 40 58 PM" src="https://github.com/user-attachments/assets/bf64149f-2d8e-42b6-94c3-caa21063211e">

### 01.05.02

### 01.05.03

<img width="1450" alt="Screen Shot 2024-10-15 at 2 40 38 PM" src="https://github.com/user-attachments/assets/1b1dc046-97ae-4e7a-89c9-0c409c6dccbf">

### 01.06.01

### 01.06.02

<img width="1460" alt="Screen Shot 2024-10-15 at 2 40 23 PM" src="https://github.com/user-attachments/assets/c42b015e-ae4c-4aba-bbc2-eea0c4df8a4c">

### 01.07.01

<img width="1443" alt="Screen Shot 2024-10-15 at 2 40 11 PM" src="https://github.com/user-attachments/assets/6e6fa4c5-dd1e-49af-a5ee-08d7d8ed3ed2">

### 01.08.01

<img width="1450" alt="Screen Shot 2024-10-15 at 2 39 49 PM" src="https://github.com/user-attachments/assets/2c01e7df-3754-4294-b3df-00ed3edc9b49">

## Organization

### 02.01.01

### 02.01.02

<img width="1423" alt="Screen Shot 2024-10-15 at 2 49 54 PM" src="https://github.com/user-attachments/assets/45c178b6-e7ab-4638-b075-49041d71a686">

### 02.01.03

<img width="1498" alt="Screen Shot 2024-10-15 at 2 50 07 PM" src="https://github.com/user-attachments/assets/4d6692d9-1c42-4d89-81f8-6a9e8cdc5868">

<img width="1417" alt="Screen Shot 2024-10-15 at 2 50 50 PM" src="https://github.com/user-attachments/assets/cb62f182-a1c9-4f5c-bfb5-d395bbe36d59">

### 02.02.01

### 02.02.02

<img width="1432" alt="Screen Shot 2024-10-15 at 2 51 06 PM" src="https://github.com/user-attachments/assets/ba0b587d-9c72-43a7-8910-b21195d4cd39">

### 02.02.03

### 02.03.01

### 02.04.01

### 02.04.02

<img width="1437" alt="Screen Shot 2024-10-15 at 2 52 46 PM" src="https://github.com/user-attachments/assets/2a6dd088-96aa-40db-a44c-799e2cf5819e">

### 02.05.01

### 02.05.02

### 02.05.03

<img width="1469" alt="Screen Shot 2024-10-15 at 2 57 38 PM" src="https://github.com/user-attachments/assets/b91fb3cd-7a7c-40f4-9edc-9c500fa8e0d1">

### 02.06.01

### 02.06.02

### 02.06.03

<img width="1474" alt="Screen Shot 2024-10-15 at 2 57 57 PM" src="https://github.com/user-attachments/assets/e551b1b0-469e-40e9-ac8a-b0f1f75d8052">

### 02.06.04

<img width="1449" alt="Screen Shot 2024-10-15 at 2 58 06 PM" src="https://github.com/user-attachments/assets/9ca73bfc-21a8-4bf0-bb97-a1b6c15c14ea">

### 02.07.01

### 02.07.02

### 02.07.03

<img width="1469" alt="Screen Shot 2024-10-15 at 2 58 34 PM" src="https://github.com/user-attachments/assets/98504fe9-4b13-414d-97cd-dd354b5858db">


## Admin

### 03.01.01

<img width="1458" alt="Screen Shot 2024-10-15 at 3 51 38 PM" src="https://github.com/user-attachments/assets/5fb56202-1d3b-4dbf-af24-4e139a0e9af7">

### 03.02.01

<img width="1442" alt="Screen Shot 2024-10-15 at 3 51 46 PM" src="https://github.com/user-attachments/assets/37c7a724-d1f4-4017-86c8-776a27f1185b">

### 03.03.01

<img width="1442" alt="Screen Shot 2024-10-15 at 3 51 53 PM" src="https://github.com/user-attachments/assets/8f99a4f3-1994-4f94-92a4-e1b7ff673b59">

### 03.03.02

### 03.04.01

<img width="1458" alt="Screen Shot 2024-10-15 at 3 51 38 PM" src="https://github.com/user-attachments/assets/5fb56202-1d3b-4dbf-af24-4e139a0e9af7">

### 03.05.01

<img width="1442" alt="Screen Shot 2024-10-15 at 3 51 46 PM" src="https://github.com/user-attachments/assets/37c7a724-d1f4-4017-86c8-776a27f1185b">

### 03.06.01

<img width="1442" alt="Screen Shot 2024-10-15 at 3 51 53 PM" src="https://github.com/user-attachments/assets/8f99a4f3-1994-4f94-92a4-e1b7ff673b59">

### 03.07.01

<img width="1442" alt="Screen Shot 2024-10-15 at 3 52 08 PM" src="https://github.com/user-attachments/assets/56e26163-a418-47cc-a3fc-3e5748b5ed5a">

# Figma
Click [here](https://www.figma.com/design/VtjTDRCn1otyKSfJV09kM4/301-Mock-up?node-id=69-4244&node-type=canvas&t=WCBl0fdj5JUX0rBZ-0) to access the editable version of the figma. This version contains the proposed Storyboard and layout of the project. Actions are defined between buttons, so use actions to see how navigation occurs between different layouts. All content is contained in the "No Login" file.

For the non-editable version, click [here](https://www.figma.com/proto/VtjTDRCn1otyKSfJV09kM4/301-Mock-up?node-id=69-4244&t=7QlETzdarHQzRKIW-1).

(Updated 2024-10-12)

1
<img width="325" alt="Screen Shot 2024-11-08 at 4 18 28 PM" src="https://github.com/user-attachments/assets/45855abd-be0f-4716-801f-8b9713acba9d">
2
<img width="336" alt="Screen Shot 2024-11-08 at 4 18 06 PM" src="https://github.com/user-attachments/assets/09a6d461-f4ee-4e06-a25b-a619141708f4">
3

<img width="327" alt="Screen Shot 2024-11-08 at 4 17 50 PM" src="https://github.com/user-attachments/assets/73038ca3-dc2f-491e-aa0b-72a475c46cec">
4
<img width="335" alt="Screen Shot 2024-11-08 at 4 17 30 PM" src="https://github.com/user-attachments/assets/867068be-785e-40d6-abeb-8dcc507dba75">
5
<img width="337" alt="Screen Shot 2024-11-08 at 4 17 04 PM" src="https://github.com/user-attachments/assets/b35b3556-8a7e-44e9-b6c0-16405ed38acc">
6
<img width="328" alt="Screen Shot 2024-11-08 at 4 15 22 PM" src="https://github.com/user-attachments/assets/c3651057-c4dd-4450-b6b0-ef6b274ec188">
7<img width="333" alt="Screen Shot 2024-11-08 at 4 15 05 PM" src="https://github.com/user-attachments/assets/968544a6-1afd-477a-a13b-a49fa2812598">
8<img width="330" alt="Screen Shot 2024-11-08 at 4 10 44 PM" src="https://github.com/user-attachments/assets/148543d3-9cfa-43f8-a5ab-f84ce5646b39">
9<img width="337" alt="Screen Shot 2024-11-08 at 4 10 04 PM" src="https://github.com/user-attachments/assets/34409ee3-ea0e-49a9-92c9-592c624e05a1">
11<img width="324" alt="Screen Shot 2024-11-08 at 4 09 30 PM" src="https://github.com/user-attachments/assets/66718b2b-e489-41a2-a7f1-80a9e246cf2b">

12<img width="324" alt="Screen Shot 2024-11-08 at 4 09 01 PM" src="https://github.com/user-attachments/assets/122971d5-cecc-4d7a-9e5f-187d55316503">
13<img width="334" alt="Screen Shot 2024-11-08 at 4 35 14 PM" src="https://github.com/user-attachments/assets/c718cac4-0395-463c-9103-0661a575e336">
14<img width="330" alt="Screen Shot 2024-11-08 at 4 34 56 PM" src="https://github.com/user-attachments/assets/5d14ad06-f09c-4981-9f52-479317508b72">
15<img width="330" alt="Screen Shot 2024-11-08 at 4 31 39 PM" src="https://github.com/user-attachments/assets/f970639f-2130-48e0-add4-7fcd7e198ec3">
16<img width="330" alt="Screen Shot 2024-11-08 at 4 27 30 PM" src="https://github.com/user-attachments/assets/8f773375-cf03-49a3-a099-5f0b8e461b73">
17<img width="333" alt="Screen Shot 2024-11-08 at 4 26 54 PM" src="https://github.com/user-attachments/assets/22f9b823-71ac-454e-903c-447aac99f1a4">
18<img width="334" alt="Screen Shot 2024-11-08 at 4 26 03 PM" src="https://github.com/user-attachments/assets/59e65cba-0b5c-4929-9b53-7fefc71ed3c8">


19<img width="334" alt="Screen Shot 2024-11-08 at 4 24 59 PM" src="https://github.com/user-attachments/assets/745093cb-29e7-48dd-9265-a5454597726f">

21<img width="327" alt="Screen Shot 2024-11-08 at 4 24 34 PM" src="https://github.com/user-attachments/assets/8d293294-70f4-42da-8bc4-4e43839ad700">
22<img width="340" alt="Screen Shot 2024-11-08 at 4 23 55 PM" src="https://github.com/user-attachments/assets/674aab31-9601-479b-a5cc-b15e55c52cea">

23<img width="340" alt="Screen Shot 2024-11-08 at 4 22 26 PM" src="https://github.com/user-attachments/assets/1b1562fe-6f40-4158-bbbd-0414f7b72083">

24<img width="328" alt="Screen Shot 2024-11-08 at 4 23 19 PM" src="https://github.com/user-attachments/assets/1d110b41-3546-49e0-811b-26dda54b4a87">
<img width="981" alt="Screen Shot 2024-11-08 at 6 01 50 PM" src="https://github.com/user-attachments/assets/ba017a6b-6f8d-41d5-86b4-befe1f791773">

