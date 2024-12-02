# Activities

Our app comprises of three different activities: Entrant, Organizer, and Admin. A user can navigate between these activities by clicking on their profile icon in the top right corner. Each activity will be given a unique icon (The user profile for Entrant, the facility profile for Organizer, and a user for Admin), the button to access the menu will change to the active activity's icon.

<img width="351" alt="Screen Shot 2024-10-15 at 3 12 01 PM" src="https://github.com/user-attachments/assets/955752d0-5461-4c8d-a649-c1798c075676">


In the presented menu, user will only see the activities that are available to them. Of default, all users can see the Entrant activity. Users can then create a facility (using the option in the menu) to get access to the Organizer activity. Additionally, users with hardcoded admin privileges will get access to the Admin activity.

|Only Entrant|Only Entrant and Organizer|Only Entrant and Admin|All Activities|
|--|--|--|--|
|<img width="353" alt="1 z-changeacc" src="https://github.com/user-attachments/assets/955752d0-5461-4c8d-a649-c1798c075676">|<img width="350" alt="c" src="https://github.com/user-attachments/assets/4901b3d0-62f6-481e-b071-2844f14bce6b">|<img width="351" alt="Screen Shot 2024-10-15 at 3 12 01 PM" src="https://github.com/user-attachments/assets/8a043a3a-5fc1-4c3c-ba67-f754bd960e48">|<img width="351" alt="Screen Shot 2024-10-15 at 3 12 01 PM" src="https://github.com/user-attachments/assets/aa5cc357-0742-4eed-9d12-5c9d5f1db936">|

## Gaining Permissions

### Entrant

To access the entrant activity, the user just needs to create an account. Any user with an account will have access to each tab within the Entrant activity under the users name.

### Organization

To access the organization activity, the user must create a facility. To do this the user must click on their profile in the top right and then click on `Add Facility`. This will direct the user to the Create Facility tab.

<img width="353" alt="1 z-changeacc" src="https://github.com/user-attachments/assets/955752d0-5461-4c8d-a649-c1798c075676">
<img width="350" alt="a" src="https://github.com/user-attachments/assets/36bcacd0-af19-42c8-b0df-31d1b8d31d9c">

Upon filling out the fields and clicking save, the user will be directed to the [Organization Facility Profile](#facility-profile). Their activity menu will then have the organization activity available under the facility's name.

<img width="350" alt="c" src="https://github.com/user-attachments/assets/8a120c1a-b84a-4f3a-9ce2-09a410326a7e">

### Admin

To access the admin activity, the user must be given admin privileges by modifying the database directly. Once modified, the Admin activity will appear in the activity menu.

# Navigation Bar

Each activity contains multiple different tabs which can be cycled through using the navigation bar at the bottom. These tabs will give access to different features available to that user category. The different tabs can be selected by tapping on the respective icon within the navigation bar or swiping left/right on the screen (this will transfer you to next icon in that direction cycling to the other beginning/end if there are no more icons). The navigation bar is present on every view that the user can navigate to excluding the Signup page on initialization and the Create Facility page.

## Entrant

|<img width="353" alt="1 a-signup" src="https://github.com/user-attachments/assets/dafb429c-959d-45df-b0ce-725a31cee210">|
|:--:|
|<h3>User Profile</h3><p>The user icon navigates to the user profile. Alongside the user's contact information and profile picture, this tab contains the ability for the user to edit their profile and profile image</p><img width="351" alt="1 b-profiletab" src="https://github.com/user-attachments/assets/8b44b79e-4564-4615-91b7-9043cfa55d39"><img width="351" alt="1 b-profiletab" src="https://github.com/user-attachments/assets/10f978a1-ba34-4a7c-aefb-d4593723a739">|
|<h3>My Events</h3><p>The calendar icon navigates to the user's current events. This list displays all events that to which the user is enrolled, invited, or on the waitlist. Each list item will navigate the user to the respective event profile. </p><img width="355" alt="1 o-myevents" src="https://github.com/user-attachments/assets/c629c41e-f11f-4897-a51e-90ca0624cc8f"><img width="350" alt="1 j-eventwaitlist" src="https://github.com/user-attachments/assets/310d2866-379d-4641-b211-bbca90e8203c">|
|<h3>Camera</h3><p>The QR icon navigates to a camera which can be used to scan QR codes. Upon scanning a QR, the user is directed to the event profile</p><img width="352" alt="1 d-qrtab" src="https://github.com/user-attachments/assets/d687f1b0-eb89-4305-9cf6-9fa556d54c62"><img width="353" alt="1 e-event" src="https://github.com/user-attachments/assets/de833684-c4d3-4dde-9a52-cf4d89f8cd47"><img width="352" alt="1 d-qrtab" src="https://github.com/user-attachments/assets/2c2b4b17-e3db-4d89-ba99-e58f7f7c2b48">|
|<h3>Notifications</h3><p>The mail icon navigates to a list of all notifications sent to the user's account. Each notification is identified by the profile image of who or what sent the message, the date the message was sent, and the text on the message. The list will be ordered by sent time with each list item navigating to a full view of the notification on tap.</p><img width="353" alt="1 m-notifications" src="https://github.com/user-attachments/assets/0c456aac-085a-4195-851e-c72cba9585f8"><img width="357" alt="1 n-notifica open" src="https://github.com/user-attachments/assets/a4ed6609-b927-41de-9474-e74fb78b640f">|

## Organizer

|<img width="353" alt="1 a-signup" src="https://github.com/user-attachments/assets/0831e701-72cb-4255-8f37-7bc68ba84611">|
|:--:|
|<h3>Facility Profile</h3><p>The user icon navigates to the Facility Profile. Alongside the facility's location and information, this tab contains the ability for the user to edit the profile and profile image</p><img width="349" alt="b" src="https://github.com/user-attachments/assets/8a120c1a-b84a-4f3a-9ce2-09a410326a7e"><img width="348" alt="d" src="https://github.com/user-attachments/assets/7c7360b4-8be4-4b96-8f6c-0ab20a429e6f">|
|<h3>Facility Events</h3><p>The calendar icon navigates to the facility's events. This list displays all events that were created under this facility. Each list item will navigate the user to the respective event profile which contains all associated users and buttons to invite/remove/notify users.</p><img width="357" alt="e" src="https://github.com/user-attachments/assets/9db13ab2-d72b-4889-adb3-07a8fe381609"><img width="354" alt="g" src="https://github.com/user-attachments/assets/c840372a-3e74-4d3d-92c0-d1e6ff977e8a"><img width="352" alt="f" src="https://github.com/user-attachments/assets/8e449022-b9b4-44b2-89ad-6abc6a89c78e">|
|<h3>Create Event</h3><p>The plus icon to the Create Event tab. This allows the user to create a new event under the facility</p><img width="358" alt="y" src="https://github.com/user-attachments/assets/613c05f6-5d9a-4db7-b6a8-1435a7198e44"><img width="358" alt="y" src="https://github.com/user-attachments/assets/445b3093-b5d5-4392-81d3-02376a781b67">|

## Admin

|<img width="351" alt="1 b-profiletab" src="https://github.com/user-attachments/assets/d0c57c11-caaa-444f-a368-c40baa140502">|
|:--:|
|<h3>Events<h3><p>The calendar icon navigates to all defined events in the database. Each list item will navigate the user to the respective event profile which contains a way to navigate to the corresponding facility and delete either. This list is ordered alphabetically and can be filtered by text like.</p><img width="353" alt="Screen Shot 2024-10-15 at 3 28 53 PM" src="https://github.com/user-attachments/assets/1528d747-9131-4beb-ab02-d691d0a7839c"><img width="352" alt="Screen Shot 2024-10-15 at 3 33 42 PM" src="https://github.com/user-attachments/assets/1264cdcf-59d6-4a11-8344-08ddbfb111dd">|
|<h3>Profiles<h3><p>The group icon navigates to all defined user profiles in the database. Each list item will navigate the user to the respective user profile which contains a method to delete the profile. This list is ordered alphabetically and can be filtered by text like.</p><img width="352" alt="Screen Shot 2024-10-15 at 3 25 26 PM" src="https://github.com/user-attachments/assets/c73e9023-cc72-4583-b6d1-e802f1676b3d"><img width="350" alt="Screen Shot 2024-10-15 at 3 25 43 PM" src="https://github.com/user-attachments/assets/81977f47-e899-4b7d-8c05-f726242cdd74"><p>If a user has a facility, the Facility link at the bottom of the profile will link to the facility page</p><img width="350" alt="Screen Shot 2024-10-15 at 3 25 43 PM" src="https://github.com/user-attachments/assets/d8b4bb12-1b8b-4500-a53e-d20baa6addc4">|
|<h3>Images<h3><p>The photo icon navigates to all defined images in the database. This list contains all profile icons for users and facilities along with all poster images for events. Each list item will display the location of the image (the user/facility/event icon and name) and on tap will display the image and a button to delete the image. This list is ordered alphabetically and can be filtered by text like.</p><img width="350" alt="Screen Shot 2024-10-15 at 3 14 41 PM" src="https://github.com/user-attachments/assets/3a88977a-aabb-4988-a68c-a11622e8c32a"><img width="349" alt="Screen Shot 2024-10-15 at 3 15 38 PM" src="https://github.com/user-attachments/assets/84b5ec9c-fcc3-41b5-bcda-af2f4872c044">|

# Generic UI Behaviours 

## Opening the App

When opening the app, the database will be querried for an account with a matching device ID. If found the, user will be brought to the [Entrant User Profile](#user-profile) and be signed into that account for the duration of the app.

<img width="351" alt="1 b-profiletab" src="https://github.com/user-attachments/assets/22f9b823-71ac-454e-903c-447aac99f1a4">

If there is no associated account, the user will be brought to a signup page. This page includes all fields to create a new account. The user cannot navigate to any other page until they have created an account. 

<img width="353" alt="1 a-signup" src="https://github.com/user-attachments/assets/57d42516-4641-4470-a33e-17df93be116a">

Once signed-up, the user will be directed to the [Entrant User Profile](#user-profile) where they can then navigate to other activities and tabs.

## Back Button

All views, excluding those that can be directly navigated to from the [navigation bar](#tabs), will contain a back button in the top left corner. This button will redirect the user to the previous view that they were on before they reached the current view. The back button will not undo any changes (including removing a user from an event or deleting a profile) but it will not save any unsaved changes (including modifying a profile without hitting the save button at the bottom).

## Database

All changes will be automatically applied to the database. For changes that need to be saved (like profile editing or creation), the database will be updated upon save. All items (events, facilities, images, notifications, user profiles) will be updated automatically when the database is modified and all changes will be reflected on the app immediately; all lists of items will automatically reflect the changes too. In the case of overlapping modifications (e.g. a user open the Edit Profile tab, the profile is then changed in the database, then the user saves their changes on the tab), the modification which occurs last will be taken.

### Story Board

![Untitled drawing-10](https://github.com/user-attachments/assets/f98131ff-b3d3-48c5-afcd-c0f78304b43d)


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

<img width="1407" alt="Screen Shot 2024-11-08 at 7 10 15 PM" src="https://github.com/user-attachments/assets/d9e8977e-8b87-44b1-91f3-3f78f7c74506">


### 02.05.01

### 02.05.02

### 02.05.03

<img width="1406" alt="Screen Shot 2024-11-08 at 7 16 48 PM" src="https://github.com/user-attachments/assets/9eb1f476-5841-4c37-88b8-ac8f91311eb8">


### 02.06.01

### 02.06.02

### 02.06.03

<img width="1474" alt="Screen Shot 2024-10-15 at 2 57 57 PM" src="https://github.com/user-attachments/assets/e551b1b0-469e-40e9-ac8a-b0f1f75d8052">

### 02.06.04

<img width="1396" alt="Screen Shot 2024-11-08 at 7 01 18 PM" src="https://github.com/user-attachments/assets/8d6281b1-69e6-49c7-a035-ae27c3432c69">


### 02.07.01

### 02.07.02

### 02.07.03 

(not part 3)
<img width="1469" alt="Screen Shot 2024-10-15 at 2 58 34 PM" src="https://github.com/user-attachments/assets/98504fe9-4b13-414d-97cd-dd354b5858db">



## Admin (plan)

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

9![Screenshot_20241202_132458](https://github.com/user-attachments/assets/c73e9023-cc72-4583-b6d1-e802f1676b3d)

8![Screenshot_20241202_132537](https://github.com/user-attachments/assets/1528d747-9131-4beb-ab02-d691d0a7839c)
7![Screenshot_20241202_132608](https://github.com/user-attachments/assets/84b5ec9c-fcc3-41b5-bcda-af2f4872c044)

6![Screenshot_20241202_132547](https://github.com/user-attachments/assets/3a88977a-aabb-4988-a68c-a11622e8c32a)
5![Screenshot_20241202_132701](https://github.com/user-attachments/assets/1264cdcf-59d6-4a11-8344-08ddbfb111dd)
4![Screenshot_20241202_132723](https://github.com/user-attachments/assets/d8b4bb12-1b8b-4500-a53e-d20baa6addc4)

3![Screenshot_20241202_133005](https://github.com/user-attachments/assets/81977f47-e899-4b7d-8c05-f726242cdd74)
2![Screenshot_20241202_133047](https://github.com/user-attachments/assets/f932512f-7850-4a87-b671-920bcdac431c)
1![Screenshot_20241202_114722](https://github.com/user-attachments/assets/8b44b79e-4564-4615-91b7-9043cfa55d39)
z![Screenshot_20241202_114851](https://github.com/user-attachments/assets/10f978a1-ba34-4a7c-aefb-d4593723a739)
y![Screenshot_20241202_115134](https://github.com/user-attachments/assets/d687f1b0-eb89-4305-9cf6-9fa556d54c62)
x![Screenshot_20241202_115204](https://github.com/user-attachments/assets/de833684-c4d3-4dde-9a52-cf4d89f8cd47)
w![Screenshot_20241202_115706](https://github.com/user-attachments/assets/2c2b4b17-e3db-4d89-ba99-e58f7f7c2b48)
v![Screenshot_20241202_115727](https://github.com/user-attachments/assets/5c2720cd-1496-45bf-ac2e-0df3ba97a85d)
u![Screenshot_20241202_115740](https://github.com/user-attachments/assets/9d45db1c-5d73-41a7-996d-f4b5e4334c2b)
t![Screenshot_20241202_115759](https://github.com/user-attachments/assets/9acbeb53-4ad7-452e-a242-c2aa488d4255)
s![Screenshot_20241202_115828](https://github.com/user-attachments/assets/adfc1386-d27c-4725-88a7-03193901497f)
r![Screenshot_20241202_115936](https://github.com/user-attachments/assets/c629c41e-f11f-4897-a51e-90ca0624cc8f)

q![Screenshot_20241202_115911](https://github.com/user-attachments/assets/310d2866-379d-4641-b211-bbca90e8203c)
p![Screenshot_20241202_121805](https://github.com/user-attachments/assets/0c456aac-085a-4195-851e-c72cba9585f8)
o![Screenshot_20241202_122909](https://github.com/user-attachments/assets/aa5cc357-0742-4eed-9d12-5c9d5f1db936)
n![Screenshot_20241202_130318](https://github.com/user-attachments/assets/a4ed6609-b927-41de-9474-e74fb78b640f)
m![Screenshot_20241202_131110](https://github.com/user-attachments/assets/9db13ab2-d72b-4889-adb3-07a8fe381609)


l![Screenshot_20241202_131129](https://github.com/user-attachments/assets/8a120c1a-b84a-4f3a-9ce2-09a410326a7e)
k![Screenshot_20241202_131152](https://github.com/user-attachments/assets/7c7360b4-8be4-4b96-8f6c-0ab20a429e6f)
j![Screenshot_20241202_131452](https://github.com/user-attachments/assets/613c05f6-5d9a-4db7-b6a8-1435a7198e44)
i![Screenshot_20241202_131519](https://github.com/user-attachments/assets/445b3093-b5d5-4392-81d3-02376a781b67)
h![Screenshot_20241202_134639](https://github.com/user-attachments/assets/c840372a-3e74-4d3d-92c0-d1e6ff977e8a)

g![Screenshot_20241202_131558](https://github.com/user-attachments/assets/01be4dd0-081f-4af7-9370-0428c30ee11e)
f![Screenshot_20241202_131620](https://github.com/user-attachments/assets/2d6ba506-d059-4d07-bbce-da6f3e727c7e)
e![Screenshot_20241202_132108](https://github.com/user-attachments/assets/8e449022-b9b4-44b2-89ad-6abc6a89c78e)
d![Screenshot_20241202_144848](https://github.com/user-attachments/assets/b548e75a-b283-41e6-999f-8704325d9ea2)


c![Screenshot_20241202_131921](https://github.com/user-attachments/assets/629fd38b-cac6-4647-8c99-5d21a1e8f268)
b![Screenshot_20241202_144627](https://github.com/user-attachments/assets/a9c02976-3edc-4b16-8332-7870ad8581a1)
a![Screenshot_20241202_144607](https://github.com/user-attachments/assets/8a043a3a-5fc1-4c3c-ba67-f754bd960e48)


