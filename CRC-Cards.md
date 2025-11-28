Welcome to the quokka-puffs-events CRC Cards wiki page!

# Model

| Database |
|------------|
| Responsibilities |
| * Works as the entry point for the entire app to access and change the data classes <br/> * A singleton class that all data actions must be ran through <br/> * This class will allow the rest of the App to be database agnostic |
| Collaborators |
| * All Fragments and Activities |

| Event |
|------------|
| Responsibilities |
| * Contains all necessary data needed for an event |
| Collaborators |
| * Database <br/> * User|

| Notif |
|------------|
| Responsibilities |
| * Contains all data needed for a specific notification <br/> * Used for all messages/notifications to and from any user types |
| Collaborators |
| * Database <br/> * User |

| User |
|------------|
| Responsibilities |
| * Contains all necessary data needed for a user |
| Collaborators |
| * Database |

# Controller

| AdminActivity |
|------------|
| Responsibilities |
| * Display Navigation Buttons <br/> * Display Registered Users <br/> * Open correct fragment based on which button is clicked |
| Collaborators |
| * AdminPhotoFragment <br/> * AdminEventFragment <br/> * AdminUserFragment <br/> * AdminNotificationFragment <br/> * SettingFragment <br/> * Database|

| AdminEventDetailsFrag |
|------------|
| Responsibilities |
| * Display the details of the selected event |
| Collaborators |
| * AdminEventFragAdapter <br/> * AdminEventFragment <br/> *   User <br/> * Event <br/> * Database |

| AdminEventFragment |
|------------|
| Responsibilities |
| * Display All Events in Database |
| Collaborators |
| * User <br/> * Database <br/> * AdminActivity <br /> * AdminEventFragAdapter |

| AdminNotificationFragment |
|------------|
| Responsibilities |
| * Display All Notifications in Database |
| Collaborators |
| * User <br/> * Database <br/> * AdminActivity <br /> * AdminNotifFragAdapter|

| AdminNotifDetailsFrag |
|------------|
| Responsibilities |
| * Display the details of the selected notification |
| Collaborators |
| * AdminNotifFragAdapter <br/> * AdminNotifFragment <br/> *   User <br/> * Event <br/> * Notif <br/> * Database |

| AdminPhotoFragment |
|------------|
| Responsibilities |
| * Display All Photos in Database |
| Collaborators |
| * User <br/> * Database <br/> * AdminActivity <br /> * AdminPhotoFragAdapter|

| AdminPhotoDetailsFragment |
|------------|
| Responsibilities |
| * Display a single Photo to user from image fragment |
| Collaborators |
| * User <br/> * Database <br/> * AdminActivity <br /> * AdminPhotoFragAdapter|

| AdminUserFragment |
|------------|
| Responsibilities |
| * Update User Database <br /> * Removes Users <br /> * View User’s Information |
| Collaborators |
| * Database <br /> * User <br /> * Notif <br /> * AdminUserFragAdapter|

| AdminUserDetailsFrag |
|------------|
| Responsibilities |
| * Display the details of the selected user|
| Collaborators |
| * AdminUserFragAdapter <br/> * AdminUserFragment <br/> * User <br/> * Event <br/> * Database |

| ChangeProfileSettings |
|------------|
| Responsibilities |
| * Display all correct buttons from xml <br /> * Allows Users to Edit Profile Settings |
| Collaborators |
| * Database <br /> * User <br /> * SettingFragment <br /> * DashboardActivity |

| DashboardActivity |
|------------|
| Responsibilities |
| * Display Navigation Buttons <br/> * Display Registered Events <br/> * Open correct fragment based on which button is clicked |
| Collaborators |
| * LoginActivity <br/> * Database <br/> * SettingsFragment <br/> * RegisterEventsFragment <br/> * HomeFragment <br/> * QRCodeFragment <br/> * NotificationFragment <br/> * EventCreateFragment|

| EntrantEventDetailsFragment |
|------------|
| Responsibilities |
| * Allows User to view details of an event |
| Collaborators |
| * User <br/> * Database <br/> * DashboardActivity <br/> * RegisterEventsFragment|

| EventCreateFragment |
|------------|
| Responsibilities |
| * Allow User to create events <br /> * Allow User to add photos, description, date, and required participant information |
| Collaborators |
| * Event <br /> * Database <br /> * Notif <br/> * DashboardActivity <br/> * User|

| EntrantEventDetailsFragment |
|------------|
| Responsibilities |
| * Allow Entrants to view events |
| Collaborators |
| * Event <br /> * Database <br /> * Notif <br/> * DashboardActivity <br/> * User|

| EditEventFragment |
|------------|
| Responsibilities |
| * Allow Organizers to edit events <br /> * Allow User to edit photos, description, date, and required participant information |
| Collaborators |
| * Event <br /> * Database <br /> * Notif <br/> * DashboardActivity <br/> * User|

| FCMManager |
|------------|
| Responsibilities |
| *  Identifies which device to send a push notification to|
| Collaborators |
| * Database <br /> * User|

| FilterSettingsFrag ????|
|------------|
| Responsibilities |
| *  Displays what filters are available for entrants to go through events|
| Collaborators |
| * |

| FindEventsFrag |
|------------|
| Responsibilities |
| *  Displays what filters are available for entrants to go through events|
| Collaborators |
| * Database <br /> * AdminEventFragAdapter|


| HomeFragment |
|------------|
| Responsibilities |
| * Allow User to see all events they are waiting for |
| Collaborators |
| * Event <br /> * Database <br/> * DashboardActivity <br/> * User <br /> * EventListFragAdapter|

| LoginActivity |
|------------|
| Responsibilities |
| * Allows User to input login information |
| Collaborators |
| * Database |

| NotificationFragment |
|------------|
| Responsibilities |
| * Allow User to see all notifications from events |
| Collaborators |
| * Database <br /> * User <br /> * NotificationArrayAdapter|

| NotificationDetailsFragment |
|------------|
| Responsibilities |
| * DIsplays notification information to entrant|
| Collaborators |
| * Database <br /> * Notif <br /> * User <br /> * Event|

| OrganizerViewParticipantsFragment |
|------------|
| Responsibilities |
| * Allow organizer's to view participants in event <br /> * Allow organizer to redraw canceled entrants <br /> * Allow organizer to create a csv of accepted entrants <br /> * Allow organizer to redraw canceled entrants <br /> * Allow organizers to go to send notifications fragment <br /> * Allow organizer to redraw canceled entrants <br /> * Allow organizer to go to OrganizerViewParticipantsInformationFragment |
| Collaborators |
| * Database <br /> * User <br /> * OrgViewParticipantsFragAdapter <br /> * Event |

| OrganizerEventDetails |
|------------|
| Responsibilities |
| * Allow organizer's to navigate to EditEventFragment, QRCode, viewing participants <br /> * Allow organizers to run the lottery|
| Collaborators |
| * Database <br /> * User <br /> * OrganizerViewParticipantsFragment <br /> * Event <br /> * EditEventFragment |

| OrganizerViewParticipantsInformationFragment |
|------------|
| Responsibilities |
| * Allow organizers view an entrant's information <br /> * Allow organizers to cancel an entrant <br /> * Allow organizers to navigate back to OrganizerViewParticipantsFragment |
| Collaborators |
| * Database <br /> * User  <br /> * Event |

| RegisterActivity |
|------------|
| Responsibilities |
| * Allow User to create an account <br/> * Send new account information to the Database |
| Collaborators |
| * Database <br/>|

| RegisterEventsFragment |
|------------|
| Responsibilities |
| * Allow User to filter and register for events |
| Collaborators |
| * Database <br /> * User <br /> * Event <br /> * EventListFragAdapter|

| SendMessageFragment |
|------------|
| Responsibilities |
| * Allows user to create a notification to send to participants|
| Collaborators |
| * Database <br /> * Event <br /> * OrganizerEventDetails <br /> * DashboardActivity|

| SettingFragment |
|------------|
| Responsibilities |
| * Allow User to see/update personal information, username, password, and email <br /> * Allow User to delete their account from the database |
| Collaborators |
| * Database <br /> * User <br /> * EventListFragAdapter|

# View

| AdminEventFragAdapter |
|------------|
| Responsibilities |
| * Update Display <br /> * Provide fragment to AdminEventFragment |
| Collaborators |
| * AdminEventFragment <br /> * Database|

| AdminNotifFragAdapter |
|------------|
| Responsibilities |
| * Update Display <br /> * Provide fragment to AdminNotifFragment |
| Collaborators |
| * AdminNotifFragment |

| AdminPhotoFragAdapter |
|------------|
| Responsibilities |
| * Update Display <br /> * Provide fragment to AdminPhotoFrag |
| Collaborators |
| * AdminPhotoFrag |

| AdminUserFragAdapter |
|------------|
| Responsibilities |
| * Update Display <br /> * Provide fragment to AdminUserFrag |
| Collaborators |
| * AdminUserFragment |

| EventListFragAdapter |
|------------|
| Responsibilities |
| * Update Display <br /> * Provide fragment to EventListFrag |
| Collaborators |
| * EntrantEventDetailsFragment <br /> * AdminActivity <br /> * DashboardActivity |

| NotificationArrayAdapter |
|------------|
| Responsibilities |
| * Update Notification <br /> * Provide fragment to AdminNotificationFragment and NotificationFragment <br /> * Update Event Status|
| Collaborators |
| * AdminNotificationFragment <br /> * NotificationFragment|

| OrgViewParticipantsFragAdapter |
|------------|
| Responsibilities |
| * Update Display <br /> * Provide fragment to OrganizerViewParticipantsFragment |
| Collaborators |
| * OrganizerViewParticipantsFragment <br /> * Database |

| LoadingActivity |
|------------|
| Responsibilities |
| * Shows loading screen when user waits to enter app |
| Collaborators |
| * LoginActivity |
