Welcome to the quokka-puffs-events wiki!

# CRC Cards

### CRC Card Outline

| Class Name |
|------------|
| Responsibilities |
| * List Responsibilities Here <br /> * Use `<br/>` To create new lines|
| Collaborators |
| List Collaborators Here |

## Controller

| DashboardInterface |
|------------|
| Responsibilities |
| Store necessary methods for the 2 dashboards|
| Collaborators |
| * DashboardActivity <br/> * AdminDashboardActivity |

| Authenticator |
|------------|
| Responsibilities |
| * Ensures User Exists <br/> * Ensures that the password is correct for the specified Username <br/> * Ensures no 2 usernames are the same|
| Collaborators |
| * LoginActivity <br/> * Database |


| DashboardActivity |
|------------|
| Responsibilities |
| * Display Navigation Buttons <br/> * Display Registered Events <br/> * Open correct fragment based on which button is clicked|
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