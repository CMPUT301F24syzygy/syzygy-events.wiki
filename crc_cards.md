# Object-Oriented Analysis: CRC Cards

## Data Classes

### User
|Responsibilities|Collaborators|
|--|--|
|Knows its device|Image
|Knows its profile information|Facility
|Knows its profile image|Event
|Knows its facility / if it has a facility|Notification
|Knows all events that its signed-up / on the waitlist for|DatabaseHandler
|Knows all notifications that have been sent to it|
|Knows if it has admin privileges|
|Can edit and change its profile information and image|
|Can receive a notification|
|Can be deleted and must delete its facility|
---
### Facility
|Responsibilities|Collaborators|
|--|--|
|Knows its profile information|Image
|Knows its profile image|Event
|Knows the events that it has created|User
|Knows the user that its created it|DatabaseHandler
|Can edit its profile information and image|
|Can create a new event|
|Can be deleted and must delete events|
---
### Event
|Responsibilities|Collaborators|
|--|--|
|Knows its profile information|Image
|Knows its poster image|Facility
|Knows the facility its created under|User
|Handles the users that are attached to the event|DatabaseHandler
|Knows the statuses of each user attached to the event|Notification
|Knows where each user signed-into the event from|
|Can retrieve a filled list of attached users based on status|
|Can send a custom notification to users based on status|
|Can send an automatic notification to specific users|
|Knows the maximum amount of users for the event|
|Can fill empty spots with a random selection of users from the waitlist and automatically notifies attached users of the results|
|Creates the QR code and handles its hashed data|
|Can edit the poster and profile information|
|Can be deleted|
---
### Notification
|Responsibilities|Collaborators|
|--|--|
|Knows who sent and who received the notification|User
|Knows if the notification has been read|DatabaseHandler
|Knows the subject and body of the notification|Event
|Knows the event associated with the notification|
---
### Image
|Responsibilities|Collaborators|
|--|--|
|Knows which data object contains the image|Event
|Knows the url to the image|Facility
|Can retrieve the image as xml objects|User
|Can be deleted|DatabaseHandler
|Can be updated|
---
### DatabaseHandler
|Responsibilities|Collaborators|
|--|--|
|Contains an active connection to the Firebase database|User
|Updates events, facilities, and users when the database is updated|Event
|Updates the database upon changes in the events, facilities and users|Facility
|Can retrieve a list of users, events, facilities, and images|Notification
|Can add/update images and notifications|Image
|Can retrieve a list of notification for a user|UserProfileEdit
|Knows if there is a user associated for a device|FacilityProfileEdit
|Can create a new facility/user/event|ImageSelector
|Handles validation of information for a facility/user/event|EventProfileEdit
||EventProfile

## Activities

### Model
|Responsibilities|Collaborators|
|--|--|
|Knows which activity is currently selected|NavigationBar
|Can switch to another activity|SignupActivity
|Can pass information from one activity to another|EntrantActivity
|Knows which activities are available to the user based on the permissions of the user|OrganizerActivity
|Can retrieve the current geolocation of the user|AdminActivity
||User
---
### NavigationBar
|Responsibilities|Collaborators|
|--|--|
|Knows which activity is currently selected|User
|Can switch to another activity|AdminActivity
|Can pass information from one activity to another|EntrantActivity
|Knows which user profile is using the application|OrganizerActivity
|Knows which activities are available to the user based on the permissions of the user|DatabaseHandler
|Can retrieve the current geolocation of the user|All Fragments
|Knows which fragment was last viewed|SignupActivity
|Knows which fragment is currently viewed|
|Knows which fragment's should be available on the navigation bar based on the activity|
|Updates the navigation bar with the available buttons|
|Updates the buttons with a selected overlay if the corresponding fragment or sub-fragment is selected|
|Updates a menu list with the available activities|
|Notifies the activity with a request to change fragments|
---

### SignupActivity
|Responsibilities|Collaborators|
|--|--|
|Knows if there is a user account association with the device|UserProfileEdit
|Handles the sign-up fragment if an account is not associated|NavigationBar

---
### EntrantActivity
|Responsibilities|Collaborators|
|--|--|
|Handles the fragments related to signing-up to events|UserProfile
|Handles the fragments related to the user profile|UserProfileEdit
|Handles the fragments related to the user's notifications|EventProfile
|Knows which fragment is currently active|MyNotifications
|Can switch between fragments|MyEntrantEvents
||FacilityProfile
||QRScan
||NavigationBar
---
### OrganizerActivity
|Responsibilities|Collaborators|
|--|--|
|Handles the fragments related to creating and modifying events|UserProfile
|Handles the fragments related to a facility's profile|FacilityProfile
|Knows which fragment is currently active|FacilityProfileEdit
|Can switch between fragments|EventProfile
||EventProfileEdit
||SendNotification
||MyFacilityEvents
||NavigationBar
---
### AdminActivity
|Responsibilities|Collaborators|
|--|--|
|Handles the fragments related to browsing and deleting user profiles|UserProfile
|Handles the fragments related to browsing and deleting events|FacilityProfile
|Handles the fragments related to browsing and deleting facilities|EventProfile
|Handles fragments which warn the user when they try to delete an item|ProfileBrowse
|Knows which fragment is currently active|EventBrowse
|Can switch between fragments|ImageBrowse
||NavigationBar

## Fragments

### UserProfile
|Responsibilities|Collaborators|
|--|--|
|Displays the user profile information|User
|Displays the user profile image|NavigationBar
|Knows if the user can edit the profile|UserProfileEdit
|Knows if the user can delete the profile|
---
### UserProfileEdit
|Responsibilities|Collaborators|
|--|--|
|Handles the fields required to edit and create a user account|User
|Validates the required fields|NavigationBar
|Updates the profile|UserProfile
||ImageSelector
---
### ImageSelector
|Responsibilities|Collaborators|
|--|--|
|Accesses the system files to allow the user to select a photo|Image
|Displays the currently selected photo|NavigationBar
---

### FacilityProfile
|Responsibilities|Collaborators|
|--|--|
|Displays the facility profile information|Facility
|Displays the facility profile image|Image
|Displays a map of the facility location|NavigationBar
|Knows if the user can edit the facility|FacilityProfileEdit
|Knows if the user can delete the facility|
---
### FacilityProfileEdit
|Responsibilities|Collaborators|
|--|--|
|Handles the fields required to create and edit a facility|Image
|Validates the required fields|Facility
|Updates the profile|NavigationBar
||FacilityProfile
||ImageSelector
---
### EventProfile
|Responsibilities|Collaborators|
|--|--|
|Displays the event information|Image
|Displays the event poster|Event
|Knows if the user can view/modify the list of users attached to the event|User
|Knows if the user can edit the event|NavigationBar
|Displays a list of users who are attached to the event|EventProfileEdit
|Displays the statuses of users who are attached to the event|SendNotification
|Allows for the user to select attached users to remove or invite|
|Handles the buttons and dialogs which interact with the lottery system|     
|Displays the QR code|
---
### EventProfileEdit
|Responsibilities|Collaborators|
|--|--|
|Handles the fields required to create and edit an event|Event
|Validates the required fields|Image
|Updates the event|NavigationBar
||EventProfile
||ImageSelector
---
### MyEntrantEvents
|Responsibilities|Collaborators|
|--|--|
|Knows which events the user is signed-up or on the waitlist for|Event
|Displays a list of attached events to the user|NavigationBar
|Handles navigation to the respective event on button click|EventProfile
|Handles the search bar|
|Can filter the displayed list based on a text like search|
---
### MyFacilityEvents
|Responsibilities|Collaborators|
|--|--|
|Knows which events have been created by the facility under the user|Facility
|Displays a list of facility's events to the user|NavigationBar
|Handles navigation to the respective event on button click|FacilityProfile
|Handles the search bar|
|Can filter the displayed list based on a text like search|
---
### MyNotifications
|Responsibilities|Collaborators|
|--|--|
|Knows which notifications have been sent to the user|Notification
|Displays the list of notifications|NavigationBar
|Can display the contents of a single notification in a dialog|
|Knows how many notifications are unread|
|Displays the number of notifications that are unread|
|Orders the list of notifications by time sent|
---
### SendNotification
|Responsibilities|Collaborators|
|--|--|
|Handles the fields required to send a notification|Notification
|Validates the required fields|NavigationBar
|Updates the database|
---
### QRScan
|Responsibilities|Collaborators|
|--|--|
|Handles the QR scan|EventProfile
|Can identify a QR code using the system camera|NavigationBar
|Knows which event to link to from the QR code|
|Navigates the user to the QR code upon detection|
|Alerts the user if the QR code is invalid|
---
### ProfileBrowse
|Responsibilities|Collaborators|
|--|--|
|Knows all the profiles in the database|User
|Displays all the profiles as a list to the user|NavigationBar
|Handles navigation to the respective profile on button click|
|Handles the search bar|
|Can filter the displayed list based on a text like search|
---
### EventBrowse
|Responsibilities|Collaborators|
|--|--|
|Knows all the events in the database|Event
|Displays all the events as a list to the user|NavigationBar
|Handles navigation to the respective event profile on button click|
|Handles the search bar|
|Can filter the displayed list based on a text like search|
---
### ImageBrowse
|Responsibilities|Collaborators|
|--|--|
|Knows all the images in the database|Image
|Displays all the images as a list to the user|NavigationBar
|Knows where which profile the images are attached to|
|Displays the respective location for each image|
|Displays the respective image on click|
|Allows the user to delete an image from the database|
|Handles the search bar|
|Can filter the displayed list based on a text like search|
---

 