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
| * Database <br/> * User <br/> * QRCode |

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

| AdminDashboardActivity |
|------------|
| Responsibilities |
| * Display Navigation Buttons <br/> * Display Registered Events <br/> * Open correct fragment based on what button is clicked |
| Collaborators |
| * User <br/> * Database |

| AdminEventFragment |
|------------|
| Responsibilities |
| * Display All Events in Database |
| Collaborators |
| * User <br/> * Database <br/> * AdminActivity <br /> * AdminEventFragAdapter|

| AdminNotificationFragment |
|------------|
| Responsibilities |
| * Display All Notifications in Database |
| Collaborators |
| * User <br/> * Database <br/> * AdminActivity <br /> * AdminNotifFragAdapter|

| AdminPhotoFragment |
|------------|
| Responsibilities |
| * Display All Photos in Database |
| Collaborators |
| * User <br/> * Database <br/> * AdminActivity <br /> * AdminPhotoFragAdapter|

| AdminUserFragment |
|------------|
| Responsibilities |
| * Update User Database <br /> * Removes Users <br /> * View User’s Information |
| Collaborators |
| * Database <br /> * User <br /> * Notif <br /> * AdminUserFragAdapter|

| Authenticator |
|------------|
| Responsibilities |
| * Authenticates User |
| Collaborators |
| * Database <br /> * User <br /> * LoginActivity <br /> * RegisterActivity|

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

| HomeFragment |
|------------|
| Responsibilities |
| * Allow User to see all events they are waiting for |
| Collaborators |
| * Event <br /> * Database <br/> * DashboardActivity <br/> * User <br /> * EventListFragAdapter|

| LoginActivity |
|------------|
| Responsibilities |
| * Allows User to input login information <br/> * Sends Information to the Authenticator |
| Collaborators |
| * Authenticator <br/> * Database |

| NotificationFragment |
|------------|
| Responsibilities |
| * Allow User to see all notifications from events |
| Collaborators |
| * Database <br /> * User <br /> * NotificationArrayAdapter|

| OrganizeEventDetails |
|------------|
| Responsibilities |
| * Allow User to run lottery system on an event |
| Collaborators |
| * Database <br /> * Event|

| QRCodeCreator |
|------------|
| Responsibilities |
| * Creates QR Code <br/> |
| Collaborators |
| * Event <br/> * Database |

| QRCodeFragment |
|------------|
| Responsibilities |
| * Opens camera to allow users to access events via QR Code <br/> |
| Collaborators |
| * Event <br/> * Database <br/> * DashboardActivity|

| RegisterActivity |
|------------|
| Responsibilities |
| * Allow User to create an account <br/> * Provides Guidelines for the app <br/> * Generate random id for a user <br/> * Send information to the Database |
| Collaborators |
| * Database <br/>|

| RegisterEventsFragment |
|------------|
| Responsibilities |
| * Allow User to filter and register for events |
| Collaborators |
| * Database <br /> * User <br /> * Event <br /> * EventListFragAdapter|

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
| * Update Display <br /> *Provide fragment to AdminPhotoFrag |
| Collaborators |
| * AdminPhotoFrag |

| AdminUserFragAdapter |
|------------|
| Responsibilities |
| * Update Display <br /> *Provide fragment to AdminUserFrag |
| Collaborators |
| * AdminUserFrag |

| EventListFragAdapter |
|------------|
| Responsibilities |
| * Update Display <br /> *Provide fragment to EventListFrag |
| Collaborators |
| * EventListFrag |

| InboxFragAdapter |
|------------|
| Responsibilities |
| * Update Display <br /> *Provide fragment to InboxFrag |
| Collaborators |
| * InboxFrag |

| NotificationArrayAdapter |
|------------|
| Responsibilities |
| * Update Notification <br /> * Provide fragment to AdminNotificationFragment and NotificationFragment <br /> * Update Event Status|
| Collaborators |
| * AdminNotificationFragment <br /> * NotificationFragment|

| SettingFragAdapter |
|------------|
| Responsibilities |
| * Update Display <br /> *Provide fragment to SettingFrag |
| Collaborators |
| * SettingFrag |


