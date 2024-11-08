# UML

Please find the uml `.uxf` file [here](https://github.com/CMPUT301F24syzygy/syzygy-events/blob/main/doc/uml.uxf)

![image](https://github.com/user-attachments/assets/ab3e1bb8-a739-4ba3-9ec0-33017beb022b)

# Model Classes

### Dissolvable

|Responsibilities|Collaborators|
|--|--|
|Designates classes which are stored in the database|[DatabaseInstance](#databaseinstance)|
|SubClasses are stored in cache and loaded dynamically|[DatabaseQuery](#databasequery)|
|Subclasses must be *dissolved* after end of use|[DatabaseInfLoadQuery](#databaseinfloadquery)|

### Database

|Responsibilities|Collaborators|
|--|--|
|Contains an active connection to the Firebase database|[DatabaseInstance](#databaseinstance)
|Updates the corresponding database instance when the database is updated|
|Updates the database upon changes in database instances|
|Creates new instances of database instances|
|Deleted database instances|
|Can load and unload instances|
|Knows which instances have been loaded for the app|
|Can fetch all loaded instances of the app|
|Handles errors within database instances and queries|

### DatabaseInstance

|Responsibilities|Collaborators|
|--|--|
|Super class of all storage classes|[Database](#database)
|Knows its properties|[User](#user)
|Knows which properties are editable and nullable|[Event](#event)
|Can edit its properties|[Facility](#facility)
|Knows if the property should cascade delete|[EventAssociation](#eventassociation)
|Notifies the database upon modifications|[Image](#image)
|Receives modifications from the database|[Notification](#notification)
|Alerts listeners of modifications|[PropertyWrapper](#propertywrapper)
|Handles validation of properties|
|Can be initialized|
|Can be deleted|
|Can auto delete if a property's instance is deleted|
|Can delete property instances upon deletion|

### DatabaseQuery

|Responsibilities|Collaborators|
|--|--|
|Queries the database for a collection of instances based on a given query|[Database](#database)
|Can apply pagination to results|[DatabaseInstance](#databaseinstance)
|Knows if its on the first/last page|
|Knows if updates or deletions have occured|
|Can refresh data|

### DatabaseInfLoadQuery

|Responsibilities|Collaborators|
|--|--|
|Queries the database for a collection of instances|[DatabaseQuery](#databasequery)
|Can apply pagination to results, adding next page to previous results|[DatabaseInstance](#databaseinstance)
|Knows if there is more data to load|
|Know if updates or deletions have occurred|
|Can refresh data|

### User
|Responsibilities|Collaborators|
|--|--|
|Can retrieve its property values|[DatabaseInstance](#databaseinstance)
|Can edit its editable property values|[Facility](#facility)
|Knows its device ID|[Image](#image)
|Knows if it has admin privileges|
|Can be deleted and deletes all its notifications and associations, its image, and its facility|

### Facility
|Responsibilities|Collaborators|
|--|--|
|Can retrieve its property values|[DatabaseInstance](#databaseinstance)
|Can edit its editable property values|[User](#user)
|Knows its organizer|[Image](#image)
|Can be deleted and deletes all its events|

### Notification

|Responsibilities|Collaborators|
|--|--|
|Can retrieve its property values|[DatabaseInstance](#databaseinstance)
|Knows who sent and who received the notification|[User](#user)
|Knows if the notification has been read|[Event](#event)
|Knows the subject and body of the notification|
|Knows the event associated with the notification|
|Can be deleted|

### Image
|Responsibilities|Collaborators|
|--|--|
|Can retrieve its property values|[DatabaseInstance](#databaseinstance)
|Knows which data object contains the image|
|Knows the url to the image|
|Can be deleted|
|Can be updated|

### Event
|Responsibilities|Collaborators|
|--|--|
|Can retrieve its property values|[DatabaseInstance](#databaseinstance)
|Can edit its editable property values|[Facility](#facility)
|Knows when its registration is open|[User](#user)
|Knows the current amount of user in the waitlist and enrolled|[EventAssociation](#eventassociation)
|Can update the count of users in the waitlist and enrolled|[DatabaseQuery](#databasequery)
|Can add a user to the waitlist|[EventQueryModifier](#eventquerymodifier)
|Can retrieve the association of a user to the event|
|Can retrieve all users associated to the event by status|
|Can modify the association status of a selection of users associated with the event|
|Can notify a selection of users associated with the event with a custom or hardcoded notification|
|Can retrieve a random selection of n users on the waitlist|
|Creates the QR code and handles its hashed data|
|Can be deleted and deletes all associations and its image|

### EventAssociation

|Responsibilities|Collaborators|
|--|--|
|Can retrieve its property values|[DatabaseInstance](#databaseinstance)
|Can edit its editable property values|[User](#user)
|Knows the status of the association between a user and an event|[Event](#event)
|Can modify the status|[EventQueryModifier](#eventquerymodifier)
|Knows where the user joined the waitlist of the event from|
|Can notify the user|
|Can be deleted|

### PropertyWrapper

|Responsibilities|Collaborators|
|--|--|
|Contains the meta data and value of a property for a database instance|[DatabaseInstance](#databaseinstance)
|Knows if the property is editable|
|Knows the type of the property|
|Knows if the property is an instance|
|Can validate the value|
|Knows if the instance property can be null|
|Knows if the instance should be deleted when the owner instance is deleted|

### EventQueryModifier

|Responsibilities|Collaborators|
|--|--|
|Contains a list of event associations|[Database](#database)
|Can notify the users of the associations|[EventAssociation](#eventassociation)
|Can update the statuses of the associations|[Event](#event)
||[User](#user)
||[Notification](#notification)


# Activities


### SyzygyApplication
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

### SyzygyApplication
|Responsibilities|Collaborators|
|--|--|
|Superclass of all activities used by the application|SignupAcitivity
|Contains helper methods for the application|EntrantActivity
||OrganizerActivity
||AdminActivity
||InitActivity
||SyzygyApplication

### SignupActivity
|Responsibilities|Collaborators|
|--|--|
|Knows if there is a user account association with the device|UserProfileEdit
|Handles the sign-up fragment if an account is not associated|NavigationBar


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

### InitActivity
|Responsibilities|Collaborators|
|--|--|
|Displays the loading bar upon initialization of the app|

# Fragments

### UserProfile
|Responsibilities|Collaborators|
|--|--|
|Displays the user profile information|User
|Displays the user profile image|NavigationBar
|Knows if the user can edit the profile|UserProfileEdit
|Knows if the user can delete the profile|

### UserProfileEdit
|Responsibilities|Collaborators|
|--|--|
|Handles the fields required to edit and create a user account|User
|Validates the required fields|NavigationBar
|Updates the profile|UserProfile
||ImageSelector

### ImageSelector
|Responsibilities|Collaborators|
|--|--|
|Accesses the system files to allow the user to select a photo|Image
|Displays the currently selected photo|NavigationBar

### FacilityProfile
|Responsibilities|Collaborators|
|--|--|
|Displays the facility profile information|Facility
|Displays the facility profile image|Image
|Displays a map of the facility location|NavigationBar
|Knows if the user can edit the facility|FacilityProfileEdit
|Knows if the user can delete the facility|

### FacilityProfileEdit
|Responsibilities|Collaborators|
|--|--|
|Handles the fields required to create and edit a facility|Image
|Validates the required fields|Facility
|Updates the profile|NavigationBar
||FacilityProfile
||ImageSelector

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

### EventProfileEdit
|Responsibilities|Collaborators|
|--|--|
|Handles the fields required to create and edit an event|Event
|Validates the required fields|Image
|Updates the event|NavigationBar
||EventProfile
||ImageSelector

### MyEntrantEvents
|Responsibilities|Collaborators|
|--|--|
|Knows which events the user is signed-up or on the waitlist for|Event
|Displays a list of attached events to the user|NavigationBar
|Handles navigation to the respective event on button click|EventProfile
|Handles the search bar|
|Can filter the displayed list based on a text like search|

### MyFacilityEvents
|Responsibilities|Collaborators|
|--|--|
|Knows which events have been created by the facility under the user|Facility
|Displays a list of facility's events to the user|NavigationBar
|Handles navigation to the respective event on button click|FacilityProfile
|Handles the search bar|
|Can filter the displayed list based on a text like search|

### MyNotifications
|Responsibilities|Collaborators|
|--|--|
|Knows which notifications have been sent to the user|Notification
|Displays the list of notifications|NavigationBar
|Can display the contents of a single notification in a dialog|
|Knows how many notifications are unread|
|Displays the number of notifications that are unread|
|Orders the list of notifications by time sent|

### SendNotification
|Responsibilities|Collaborators|
|--|--|
|Handles the fields required to send a notification|Notification
|Validates the required fields|NavigationBar
|Updates the database|

### QRScan
|Responsibilities|Collaborators|
|--|--|
|Handles the QR scan|EventProfile
|Can identify a QR code using the system camera|NavigationBar
|Knows which event to link to from the QR code|
|Navigates the user to the QR code upon detection|
|Alerts the user if the QR code is invalid|

### ProfileBrowse
|Responsibilities|Collaborators|
|--|--|
|Knows all the profiles in the database|User
|Displays all the profiles as a list to the user|NavigationBar
|Handles navigation to the respective profile on button click|
|Handles the search bar|
|Can filter the displayed list based on a text like search|

### EventBrowse
|Responsibilities|Collaborators|
|--|--|
|Knows all the events in the database|Event
|Displays all the events as a list to the user|NavigationBar
|Handles navigation to the respective event profile on button click|
|Handles the search bar|
|Can filter the displayed list based on a text like search|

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


 