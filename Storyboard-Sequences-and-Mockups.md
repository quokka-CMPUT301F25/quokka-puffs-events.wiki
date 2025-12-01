# Table Of Contents


## Overview

***



![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/Quokka.png)
Note: Red circles, mouse pointers, and similar will not be incorporated in the final design. Assume these objects to simulate user action / interaction with UI.

## Loading Screen & Login/Register

***


![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/QuokkaLoadingScreen.png)


* Accessed from: User opening the app
* Details:
> * Displays app logo and name on screen as user loads into the app upon opening


![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/Login.png)


(US 01.07.01) => An entrant device should contain account information so that they do not need to sign in again when they open the app. 
* Accessed from : User opening app (applies to both returning and new users)
* Details:
> * Authentication provided by firebase
> * Provides added security so users can sign in with their email accounts


![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/Register.png)


(US 01.02.01) => An entrant should be able to provide their own personal information such as name, email and an optional phone number in the app.
* Accessed from: User joining app for the first time (Clicking the Register Button)
* Details:
> * Screen for new users to add necessary app details
> * Users will enter their email, password, first and last name, birthday (MM/DD/YYYY) and (optional) phone number


# Entrant/Participant Views

## Dashboard

***


![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/DashboardFragment.png)



### Dashboard Fragment


![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/Dashboard.png)


(US 01.02.03) => An entrant should have access to a history of events they have registered for, regardless of being selected or not.
* Accessed from: User signing in / registering into the app 
* Details:
> * Screen for users to access all events they have signed up for
> * Users are able to click into the details of the event
> * Users are able to remove themselves from lottery pool before lottery process starts


### View Event Details


![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/EntrantEventDetails.png)


(US 01.05.04) => An entrant should be able to access how many people are on the waiting list

(US 01.05.05) => An entrant should be able to access the guidelines for the lottery process.
* Accessed from: User clicking details button on event
* Details:
> * Users can view the number of participants waiting for an event
> * Users can read through guidelines for lottery process for an event
> * Users are able to remove themselves from lottery pool before lottery process starts 

## Settings

***



![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/ViewProfileSettings.png)


### Edit Profile & Fragment

***



![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/ChangeProfileSettingsFragment.png)




(US 01.02.02) => As an entrant I want to update information such as name, email and contact information on my profile.

(US 01.02.04) => As an entrant, I want to delete my profile if I no longer wish to use the app.

(US 01.04.03) => As an entrant I want to opt out of receiving notifications from organizers and admins.

* Accessed from: User clicking edit details button within the settings
* Details:
> * Users can update any of their details including name, email, phone number, DOB, and preference for notifications
> * Users can chose to delete their entire account
> * Users can chose if they would like to receive notifications from organizers and admins

## Event Dashboard

***



![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/EntrantFindEvent.png)




### Event Dashboard Fragment


![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/EventListContent.png)


(US 01.01.01) => As an entrant, I want to join the waiting list for a specific event

(US 01.01.03) => As an entrant, I want to be able to see a list of events that I can join the waiting list for.

(US 01.01.02) => As an entrant, I want to leave the waiting list for a specific event

* Accessed from: User clicking on the events button on the navigation bar.
* Details:
> * Users can see events that they could sign up for
> * Users can join the waiting list for events by pressing the "register" button
> * Users can chose to opt out of an event they had registered for

## Event Filter

***



![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/filterEvents.png)


### Event Filter Fragment

![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/filterEventsFragment.png)



(US 01.01.04) => As an entrant, I want to filter events based on my interests and availability

* Accessed from: User clicking on the filter button within the events dashboard.
* Details:
> * User can chose characteristics of events to filter for


## Notifications

***



![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/ViewNotificationsDashboard.png)


(US 01.04.01) => As an entrant I want to receive notification when I am chosen to participate from the waiting list (when I "win" the lottery).

(US 01.04.02) => As an entrant I want to receive notification of when I am not chosen on the app (when I "lose" the lottery).

(US 01.05.02) => As an entrant I want to be able to accept the invitation to register/sign up when chosen to participate in an event.

(US 01.05.03) => As an entrant I want to be able to decline an invitation when chosen to participate in an event.

* Accessed from : User clicking on the notification navigation button.
* Details:
> * User can see all invitations from events that they had joined
> * User can chose to accept or decline and invitations that they receive
> * User can see if they have not been chosen for an event because of a notification

## QRCode Scan / Joining Event Through QR code

***


![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaMockUps/ScanQRCode.png)



![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/QrCodeEventDetails.png)


(US 01.06.01) => As an entrant I want to view event details within the app by scanning the promotional QR code.

(Us 01.06.02) => As an entrant I want to be able to sign up for an event from the event details.

* Accessed from: User clicking on the plus icon in the navigation bar.
* Details:
> * User can scan a QR code to take them to the details page of an event.
> * User can use that same details page to register for an event.

# Organizer Views

***

## Making an Event

***



![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/OrganizerCreateEvent.png)


### Event Fragment


![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/CreatEventFragment.png)


(US 02.01.01) => As an organizer I want to create a new event and generate a unique promotional QR code that links to the event description and event poster in the app.

(US 02.01.04) => As an organizer, I want to set a registration period.

(US 02.02.01) => As an organizer I want to enable or disable the geolocation requirement for my event.

(US 02.03.01) As an organizer I want to OPTIONALLY limit the number of entrants who can join my waiting list.

* Accessed from: Organizer clicks on the plus icon in the navigation bar.
* Details:
> * Organizer can create an event for users to register for.
> * Organizer can set when the registration period for an event opens and closes.
> * Organizer can enable or disable the geolocation requirements for the event.

## Event Settings / Intractable
### Edit Event Details

***

![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/OrganizerViewEventDashbaords.png)

(US 02.05.02) => As an organizer I want to set the system to sample a specified number of attendees to register for the event.

* Accessed from: Organizer clicks on details on an event they own.
* Details:
> * Organizer can click the Run Lottery button to sample a number of entrants from the waiting list


(US 02.04.02) As an organizer I want to update an event poster to provide visual information to entrants. 

* Accessed from: Organizer clicks on Change Details button in OrganizerEventDetails.
* Details:
> * Organizer can change/add photos for the event

### View Participants / View Final Participants / Send Notifications / Draw / Make CSV

***



![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/OrganizerViewParticipants.png)


![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaMockUps/ViewFinalParticipants.png)

![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/OrganizerCreateNotification.png)


(US 02.07.01) => As an organizer I want to send notifications to all entrants on the waiting list

(US 02.07.02) => As an organizer I want to send notifications to all selected entrants

(US 02.07.03) => As an organizer I want to send a notification to all cancelled entrants

(US 02.05.03) => As an organizer I want to be able to draw a replacement applicant from the pooling system when a previously selected applicant cancels or rejects the invitation.

(US 02.06.01) => As an organizer I want to view a list of all chosen entrants who are invited to apply.

(US 02.06.02) => As an organizer I want to see a list of all the cancelled entrants.

(US 02.06.03) => As an organizer I want to see a final list of entrants who enrolled for the event.

(US 02.06.04) => As an organizer I want to cancel entrants that did not sign up for the event

(US 02.06.05) => As an organizer I want to export a final list of entrants who enrolled for the event in CSV format.

(US 02.05.02) => As an organizer I want to set the system to sample a specified number of attendees to register for the event.

* Accessed from: Organizer clicks on View participants button in OrganizerEventDetails.
* Details:
> * Organizer can see a list of all entrants as well as their status (i.e. Accepted, Pending, Cancelled, Rejected).
> * Organizer can click the Draw button to redraw all of the entrants who rejected/cancelled the invitation.
> * Organizer can click the CSV button to export the list of entrants into a CSV file.
> * Organizer can click on a entrant to see their details.

### View Participant Information
***



![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/OrganizerViewParticipantsInformation.png)

US 02.02.02 As an organizer I want to see on a map where entrants joined my event waiting list from. 

* Accessed from: Organizer clicks on a participant.
* Details:
> * Organizer can see a details about the participant such as
>      * Name
>      * Status
>      * Location (If enabled in event details)

# Admin View
***


## Monitor All Events
***



![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/AdminViewAllEvents.png)

![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/adminEventDetailsFragment.png)



(US 03.04.01) => As an administrator, I want to be able to browse events.

(US 03.01.01) => As an administrator, I want to be able to remove events.

* Accessed from: Admin clicking on the events navigation bar button.
* Details:
> * Admin can see all events currently on the app
> * Admin can remove any events from the app by clicking the delete button
> * Admin can see event details by pressing the "details" button

## Monitor All Users

***



![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/AdminUserBrowse.png)


(US 03.02.01) => As an administrator, I want to be able to remove profiles.

(US 03.05.01) => As an administrator, I want to be able to browse profiles.

(US 03.07.01) => As an administrator I want to remove organizers that violate app policy.

* Accessed from: Admin clicking on the users navigation bar button.
* Details:
> * Admin can see all users currently saved on the app
> * Admin can remove any user from the app by clicking the delete button
> * Admin can view user details by pressing the "view" button

## Monitor All Photos

***



![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/AdminViewAllImages.png)

![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/AdminImageDetailsFragment.png)


(US 03.03.01) => As an administrator, I want to be able to remove images.

(US 03.06.01) => As an administrator, I want to be able to browse images that are uploaded so I can remove them if necessary.

* Accessed from: Admin clicking on the photos navigation bar button.
* Details:
> * Admin can see all photos that have been uploaded
> * Admin can remove any photo from the app by clicking the X button

## Monitor All Notifications

***


![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/AdminViewAllNotifs.png)


![](https://github.com/quokka-CMPUT301F25/quokka-puffs-events/blob/main/doc/assets/Concepts/QuokkaFinalImages/Screenshot%202025-11-30%20at%2010.46.35%E2%80%AFPM.png)


(US 03.08.01) => As an administrator, I want to review logs of all notifications sent to entrants by organizers.

* Accessed from: Admin clicking on the notification navigation bar button.
* Details:
>* Admin can view all notifications sent to entrants by organizers.

