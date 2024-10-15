# Overview

## Activities

Our app comprises of three different activities: Entrant, Organizer, and Admin. A user can navigate between these activities by clicking on their profile icon in the top right corner. Each activity will be given a unique icon (The user profile for Entrant, the facility profile for Organizer, and a gear for Admin), the button to access the menu will change to the active activity's icon.

-- Menu with all three

In the presented menu, user will only see the activities that are available to them. Of default, all users can see the Entrant activity. Users can then create a facility (using the option in the menu) to get access to the Organizer activity. Additionally, users with hardcoded admin privileges will get access to the Admin activity.

|Only Entrant|Only Entrant and Organizer|All Activities|
|--|--|--|
|<img width="353" alt="1 z-changeacc" src="https://github.com/user-attachments/assets/60a84ba1-1c03-4014-8aab-b18a721a8c90">|<img width="350" alt="c" src="https://github.com/user-attachments/assets/8b9625a7-2689-4613-a350-7bc14b880add">|-- PUT menu with three here|

Each activity contains multiple different tabs which can be cycled through using the navigation bar at the bottom. These tabs will give access to different features available to that user category. The different tabs can be selected by tapping on the respective icon within the navigation bar or swiping left/right on the screen (this will transfer you to next icon in that direction cycling to the other begining/end if there are no more icons)

|<h3>Entrant</h3>|
|:--:|
|<img width="353" alt="1 a-signup" src="https://github.com/user-attachments/assets/d36959e4-68ff-48ce-a7a3-f0ad94c13b5c">|
|<h4>User Profile</h4><p>The user icon navigates to the user profile. Alongside the user's contact information and profile picture, this tab contains the ability for the user to edit their profile and profile image</p><img width="351" alt="1 b-profiletab" src="https://github.com/user-attachments/assets/f79a1af6-f50c-434b-bb6e-67baf44ffacd">|
|<h4>My Events</h4><p>The calendar icon navigates to the user's current events. This list displays all events that to which the user is enrolled, invited, or on the waitlist. Each list item will navigate the user to the respective event profile. This list is ordered alphabetically and can be filtered by text like.</p><img width="355" alt="1 o-myevents" src="https://github.com/user-attachments/assets/430ebb2a-abdb-406b-86e2-25b160ed740a"><img width="350" alt="1 j-eventwaitlist" src="https://github.com/user-attachments/assets/a9fb2000-230e-46a4-bd60-21e2bf1655af">|
|<h4>Camera</h4><p>The square icon navigates to a camera which can be used to scan QR codes. Upon scanning a QR, the user is directed to the event profile</p><img width="352" alt="1 d-qrtab" src="https://github.com/user-attachments/assets/f4e088ed-ae91-4c3f-b8c7-0feab9cf1523"><img width="353" alt="1 e-event" src="https://github.com/user-attachments/assets/a0aa4858-5a5a-4ed3-b285-168d392f8d8e">|
|<h4>Notifications</h4><p>The mail icon navigates to a list of all notifications sent to the user's account. Each notification is identified by the profile image of who or what sent the message, the date the message was sent, and the text on the message. The list will be ordered by sent time with each list item navigating to a full view of the notification on tap.</p><img width="353" alt="1 m-notifications" src="https://github.com/user-attachments/assets/38a3b732-a770-4504-b748-14300c6bf442"><img width="357" alt="1 n-notifica open" src="https://github.com/user-attachments/assets/79b7da78-44c9-4791-a1b3-fcf759f2da48">|

|<h3>Organizer</h3>|
|:--:|
|<img width="353" alt="1 a-signup" src="https://github.com/user-attachments/assets/0bc16575-5fa2-495d-88d1-4da32391a6f7">|
|<h4>Facility Profile</h4><p>The user icon navigates to the Facility Profile. Alongside the facility's location and information, this tab contains the ability for the user to edit the profile and profile image</p><img width="349" alt="b" src="https://github.com/user-attachments/assets/57e93e7b-8c31-4d15-be7e-d18b07adb181"><img width="348" alt="d" src="https://github.com/user-attachments/assets/95bdd825-37bf-47ba-9b5c-65949b2a23c6">|
|<h4>Facility Events</h4><p>The calendar icon navigates to the facility's events. This list displays all events that were created under this facility. Each list item will navigate the user to the respective event profile which contains all associated users and buttons to invite/remove users. This list is ordered alphabetically and can be filtered by text like.</p><img width="357" alt="e" src="https://github.com/user-attachments/assets/114fba0b-b566-4e52-b06f-a1db7fe28362"><img width="352" alt="f" src="https://github.com/user-attachments/assets/1efe8112-0e3e-438f-8d7c-b18345956a4a"><img width="354" alt="g" src="https://github.com/user-attachments/assets/27b8606f-8b45-4f97-9833-956b905deedf">|
|<h4>Create Event</h4><p>The plus icon to the Create Event tab. This allows the user to create a new event under the facility</p><img width="358" alt="y" src="https://github.com/user-attachments/assets/cf23b70f-9540-428b-bd1d-3e21a238cdba">|

|Admin
|:--:|
|Admin navigation bar image|
||




<p>
<img width="353" alt="1 a-signup" src="https://github.com/user-attachments/assets/9f4f11d8-7a4e-402a-b5fd-3a38adea325f">

<img width="351" alt="1 b-profiletab" src="https://github.com/user-attachments/assets/f79a1af6-f50c-434b-bb6e-67baf44ffacd">

open app for first time on device (01.02.01) ^          (01.07.01) ^    





<img width="351" alt="1 c-profileedit" src="https://github.com/user-attachments/assets/4262fd4c-6b39-4c7d-9038-a686cab42898">

<img width="352" alt="1 d-qrtab" src="https://github.com/user-attachments/assets/f4e088ed-ae91-4c3f-b8c7-0feab9cf1523">
h
<img width="353" alt="1 e-event" src="https://github.com/user-attachments/assets/a0aa4858-5a5a-4ed3-b285-168d392f8d8e">
g
<img width="355" alt="1 f-eventposter" src="https://github.com/user-attachments/assets/1176c185-7263-4e83-9b80-31285b2ad5bf">
f
<img width="352" alt="1 g-event(facility)" src="https://github.com/user-attachments/assets/57d8ef17-2230-474b-a751-a95effb05800">
e
<img width="354" alt="1 h-facility" src="https://github.com/user-attachments/assets/9896b7c8-8304-41cc-9bba-2ceaca3a4b19">
a
<img width="349" alt="1 i-eventwgeo" src="https://github.com/user-attachments/assets/c346faa3-8351-45a3-9440-a321dd347062">
b
<img width="350" alt="1 j-eventwaitlist" src="https://github.com/user-attachments/assets/a9fb2000-230e-46a4-bd60-21e2bf1655af">
c
<img width="350" alt="1 k-eventinvited" src="https://github.com/user-attachments/assets/f4c729d2-7fb5-47e5-9fc8-2751673adf56">
d
<img width="347" alt="1 l-eventenrolled" src="https://github.com/user-attachments/assets/88c64c67-0c11-4c03-ac71-f0d763025c68">

<img width="353" alt="1 m-notifications" src="https://github.com/user-attachments/assets/38a3b732-a770-4504-b748-14300c6bf442">


<img width="357" alt="1 n-notifica open" src="https://github.com/user-attachments/assets/79b7da78-44c9-4791-a1b3-fcf759f2da48">

<img width="355" alt="1 o-myevents" src="https://github.com/user-attachments/assets/430ebb2a-abdb-406b-86e2-25b160ed740a">

<img width="353" alt="1 z-changeacc" src="https://github.com/user-attachments/assets/60a84ba1-1c03-4014-8aab-b18a721a8c90">





















<img width="350" alt="a" src="https://github.com/user-attachments/assets/7e41d418-269b-4ab3-9824-226a565ccb44">1
<img width="349" alt="b" src="https://github.com/user-attachments/assets/57e93e7b-8c31-4d15-be7e-d18b07adb181">2
<img width="350" alt="c" src="https://github.com/user-attachments/assets/8b9625a7-2689-4613-a350-7bc14b880add">3

<img width="348" alt="d" src="https://github.com/user-attachments/assets/95bdd825-37bf-47ba-9b5c-65949b2a23c6">4
<img width="357" alt="e" src="https://github.com/user-attachments/assets/114fba0b-b566-4e52-b06f-a1db7fe28362">5
<img width="352" alt="f" src="https://github.com/user-attachments/assets/1efe8112-0e3e-438f-8d7c-b18345956a4a">6
<img width="354" alt="g" src="https://github.com/user-attachments/assets/27b8606f-8b45-4f97-9833-956b905deedf">7
<img width="352" alt="h" src="https://github.com/user-attachments/assets/142ce4b2-f425-4e72-ac32-240b930dcaa6">8
<img width="355" alt="i" src="https://github.com/user-attachments/assets/2bd6c536-5138-48b6-b136-3a6ee4c870da">9
<img width="354" alt="j" src="https://github.com/user-attachments/assets/d2ae020f-2669-4181-b399-c7c6e1a92af6">
<img width="358" alt="y" src="https://github.com/user-attachments/assets/cf23b70f-9540-428b-bd1d-3e21a238cdba">






