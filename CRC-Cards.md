# Event

### EventDBCollection
|Responsibilities|Collaborators|
|-----|-----|
|Connects to the Firebase| DBConnector|
|Adds event details to the Firebase|Event|
|Gets event details from the Firebase|Admin|
|Edit/Delete event details from the Firebase|Organizer|

### CreateEventActivity
|Responsibilities|Collaborators|
|-----|-----|
|Manage the creation of new events in the application|DBConnector|
|Collect user input for event details such as name, description, start time, end time, and location|Fire-store database|
|Display UI elements for entering event information, including EditText fields and Buttons|
|Handle user interactions such as selecting an image for the event poster and generating QR codes|
|Validate user input to ensure it meets required criteria|
|Communicate with the Firebase Firestore database to store event data|

### Event
|Responsibilities|Collaborators|
|-----|-----|
|Store information about the event such as name, description, start time, end time, location, attendee capacity, organizer ID, signed-up attendees, and checked-in attendees|EventDBCollection|
|Keeps Event name|Admin|
|Keeps Event QR code|QRCodeGenerator|
|Keeps event promo QR code|Organizer|
|Keeps organizer name|EventDBCollection|
|Keeps event poster image|Attendees|
|Keeps number of attendees|
|Keeps list of attendees|
|Represent an event in the application|
|Provide methods to sign up attendees for the event, check if the event has reached capacity, and manage attendee lists|
|Store and retrieve information about the event's check-in status|

### ViewEventActivity
|Responsibilities|Collaborators|
|-----|-----|
|Display event details such as description, start time, end time, location, poster image, etc|Fire-store database|
|Provide functionality for editing the event details|Announcement|
|Provide functionality for viewing the event location on a map|AnnouncementsAdapter|
|Allow adding announcements to the event|Attendee|
|Display a list of announcements related to the event|AttendeeAdapter|
|Provide functionality for sharing the event QR code|
|Display a list of attendees for the event|
|Determine if the current user is an attendee of the event|

# ATTENDEE
### Attendees
|Responsibilities|Collaborators|
|-----|-----|
|Scan QR code to get into event|Event|
|Upload profile photo|EventDBCollection|
|Keeps profile details(name,etc)|Organizer|
|Receive notification| |
|Sign up event|
|View the events|

### AttendeeDBCollection
|Responsibilities|Collaborators|
|-----|-----|
|Connects to the Firebase|DBConnector|
|Adds attendee details to the Firebase|Attendee|
|Gets attendee details from the Firebase|Admin|
|Edit/Delete attendee details from Firebase|Organizer|

### AttendeeAdapter
|Responsibilities|Collaborators|
|-----|-----|
|Display a list of attendees in a ListView or Spinner|Attendee|
|Inflate the layout for each attendee item|
|Populate each item with the corresponding attendee's username|

# ORGANIZERS
### ORGANIZERS
|Responsibilities|Collaborators|
|-----|-----|
|Organizer details (username, password)|Event
|Create and manage events|QRCodeGenerator
|Generate QR code for the events|AttendeeDBCollection
|View the list of the attendees|Attendee
|Send notifications to the attendees|
|Upload event poster|
|Share QR code image to other applications|
|See the signed up list|
|Limit the number of attendees for the event|


### OrganiserDBCollection
|Responsibilities|Collaborators|
|-----|-----|
|Connects to the Firebase|DBConnector
|Adds organizer details to the Firebase|Attendee
|Gets organizer details from the Firebase|Admin
|Edit/Delete organizer details from Firebase|Organizer


# ADMIN
### Admin
|Responsibilities|Collaborators|
|-----|-----|
|Can delete events|Event
|Can delete profiles (attendees, organizers)|Organizers
|Can delete images|Attendees
|Can browse events|
|Can browse profiles|
|Can browse images|

# Functionalities

### Helpers
|Responsibilities|Collaborators|
|-----|-----|
|Create Document ID|Fire-store database|
|Convert Bitmap to Base64|
|Convert Base64 to Bitmap|

Convert a Base64-encoded string back to a Bitmap image.
### QRCodeGenerator
|Responsibilities|Collaborators|
|-----|-----|
|Create the QR codes|Event|
|Link to the events|Organizer|
|Make digital device readable|

### ImageController
|Responsibilities|Collaborators|
|-----|-----|
|Store images |Fire-store database|
|Upload images|Camera|
|Delete images|
|Modify images|
|Access phone camera|
|Access phone photos|

### Geolocation
|Responsibilities|Collaborators|
|-----|-----|
|Knows attendee location|Attendees|
|Shows map|Organizers |
|Allows enabling or disabling|Admin|
|Knows event’s QR Code and location|

### DBConnector
|Responsibilities|Collaborators|
|-----|-----|
|Connects to fire-store database|Fire-store database|

### CaptureAct
|Responsibilities|Collaborators|
|-----|-----|
|Extend the functionality of the `CaptureActivity` class|CaptureActivity|

### QRScannerActivity
|Responsibilities|Collaborators|
|-----|-----|
|Scan QR codes using the device's camera|camera|
|Display a prompt for the user to enable flash when scanning|
|Enable beeping sound when a QR code is successfully scanned|
|Lock the orientation of the screen during scanning|
|Launch the camera activity for scanning QR code|
|Retrieve the scanned QR code content and display it in an alert dialog|
|Provide functionality to navigate to another activity with the scanned QR code content|

# Profile
### EditProfileFragment
|Responsibilities|Collaborators|
|-----|-----|
|Display a fragment for editing user profile information|profile|
|Inflate the layout for the edit profile fragment|
|Handle creation of the fragment and initialization of parameters|
|Provide a factory method for creating instances of the fragment|

### CreateProfileActivity
|Responsibilities|Collaborators|
|-----|-----|
|Manage the creation of user profiles in the application|DBConnector|
|Collect user input for profile details such as name, email, phone number, and homepage URL|Fire-store database|
|Display UI elements for entering profile information, including EditText fields and Buttons|Profile|
|Handle user interactions such as selecting a profile image and confirming profile creation|
|Validate user input to ensure it meets required criteria, such as email and phone number formats|
|Communicate with the Firebase Firestore database to store user profile data|
|Generate a default profile image based on the user's initials if no image is provided|

### Profile
|Responsibilities|Collaborators|
|-----|-----|
|Store and manage user profile information, such as user name, phone number, email, and homepage|EditProfileFragment|
|Provide methods to retrieve and modify user profile data|CreateProfileActivity|
|Provide functionality to set and get the unique user ID for Firebase reference|

### ProfileActivity
|Responsibilities|Collaborators|
|-----|-----|
|Display the user's profile information, such as name, email, and phone number|profile|
|Provide functionality for the user to edit their profile|
|Provide navigation back to the homepage|

### ViewProfileActivity
|Responsibilities|Collaborators|
|-----|-----|
|Display the user's profile information, such as name, email, phone number, etc|Profile|
|Provide functionality for viewing and managing the user's profile details|


# Announcement
### AddAnnouncementFragment
|Responsibilities|Collaborators|
|-----|-----|
|Display a dialog to allow the user to add an announcement|Announcements|
|Communicate with the hosting Activity to add the announcement|
|Create an AlertDialog to display the add announcement dialog|

### AnnouncementsAdapter
|Responsibilities|Collaborators|
|-----|-----|
|Display a list of announcements in a ListView or Spinner|Announcement|
|Inflate the layout for each announcement item|
|Populate each item with the corresponding announcement text|

### Announcement
|Responsibilities|Collaborators|
|-----|-----|
|Maintain the text content of an announcement|AddAnnouncementFragment|
|Provide access to the announcement text|AnnouncementsAdapter|
|Allow modification of the announcement text|

# HomePage

### HomepageActivity
|Responsibilities|Collaborators|
|-----|-----|
|Respond to user actions on the homepage, such as button clicks and list item selections|Event|
|Launch other activities to perform corresponding actions|EventDBCollection|
|Initialize the homepage view elements, such as buttons, images, etc|
|Load and display a list of events|
|Handle events when items in the event list are clicked|

### HomepageOrganizer
|Responsibilities|Collaborators|
|-----|-----|
|Respond to user actions on the organizer's homepage, such as button clicks|profile|
|Launch other activities to perform corresponding actions|CreateEventActivity|
|Initialize the organizer's homepage view elements, such as buttons and images|
|Provide functionality for the organizer to create events|
|Provide functionality for the organizer to navigate back to the main homepage|





