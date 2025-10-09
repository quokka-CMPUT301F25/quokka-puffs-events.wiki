Welcome to the quokka-puffs-events wiki!

# CRC Cards

### CRC Card Outline

| Class Name |
|------------|
| Responsibilities |
| * List Responsibilities Here <br /> * Use `<br/>` To create new lines |
| Collaborators |
| List Collaborators Here |

## Model

## Controller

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

## View