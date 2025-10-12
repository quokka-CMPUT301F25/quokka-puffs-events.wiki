Welcome to the quokka-puffs-events CRC Cards wiki page!

# CRC Card Outline

| Class Name |
|------------|
| Responsibilities |
| * List Responsibilities Here <br /> * Use `<br/>` To create new lines |
| Collaborators |
| List Collaborators Here |

# Model

| User |
|------------|
| Responsibilities |
| * Contains all necessary data needed for a user |
| Collaborators |
| * Database |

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

| QRCode |
|------------|
| Responsibilities |
| * Contains all data needed for a QRCode to an event |
| Collaborators |
| * Database |

| Database |
|------------|
| Responsibilities |
| * Works as the entry point for the entire app to access and change the data classes <br/> * A singleton class that all data actions must be ran through <br/> * This class will allow the rest of the App to be database agnostic |
| Collaborators |
| * All Fragments and Activities |

# Controller

| DashboardInterface |
|------------|
| Responsibilities |
| Store necessary methods for the 2 dashboards |
| Collaborators |
| * DashboardActivity <br/> * AdminDashboardActivity |

| Authenticator |
|------------|
| Responsibilities |
| * Ensures User Exists <br/> * Ensures that the password is correct for the specified Username <br/> * Ensures no 2 usernames are the same |
| Collaborators |
| * LoginActivity <br/> * Database |


| DashboardActivity |
|------------|
| Responsibilities |
| * Display Navigation Buttons <br/> * Display Registered Events <br/> * Open correct fragment based on which button is clicked |
| Collaborators |
| * LoginActivity <br/> * Database <br/> * SettingsFrag <br/> * EventsListFrag <br/> * InboxFrag |

| LoginActivity |
|------------|
| Responsibilities |
| * Allows User to input login information <br/> * Sends Information to the Authenticator |
| Collaborators |
| * Authenticator <br/> * Database |


| RegisterActivity |
|------------|
| Responsibilities |
| * Allow User to create an account <br/> * Provides Guidlines for the app <br/> * Generate random id for a user <br/> * Send information to the Database |
| Collaborators |
| * Database <br/>|

| AdminDashboardActivity |
|------------|
| Responsibilities |
| * Display Navigation Buttons <br/> * Display Registered Events <br/> * Open correct fragment based on what button is clicked |
| Collaborators |
| * User <br/> * Database |

| QRCodeCreator |
|------------|
| Responsibilities |
| * Creates QR Code <br/> |
| Collaborators |
| * Event <br/> * Database |

| AdminPhotoFrag |
|------------|
| Responsibilities |
| * Update Photo Gallery <br /> * View All Photos |
| Collaborators |
| * Database <br /> * Photo |

| AdminUserFrag |
|------------|
| Responsibilities |
| * Update User Database <br /> * Removes Users <br /> * View User’s Information |
| Collaborators |
| * Database <br /> * User <br /> * Notif |

| SettingFrag |
|------------|
| Responsibilities |
| * Allow User to see/update personal information, username, password, and email <br /> * Allow User to delete their account from the database |
| Collaborators |
| * Database <br /> * User |

| EventsListFrag |
|------------|
| Responsibilities |
| * Display the list of all events available on database |
| Collaborators |
| * Event <br /> * Database |

| EventCreateFrag |
|------------|
| Responsibilities |
| * Allow User to create events <br /> * Allow User to add photos, description, date, and required participant information |
| Collaborators |
| * Event <br /> * Database <br /> * Notif |

| InboxFrag|
|------------|
| Responsibilities |
| * Display notifications for events in which User signed up for |
| Collaborators |
| * Notif <br /> * Database |

# View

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


| SettingFragAdapter |
|------------|
| Responsibilities |
| * Update Display <br /> *Provide fragment to SettingFrag |
| Collaborators |
| * SettingFrag |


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

