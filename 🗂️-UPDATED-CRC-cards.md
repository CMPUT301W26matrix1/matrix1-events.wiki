## Class- User (ENTRANT)

| Responsibilities | Collaborators |
|------------------|---------------|
| Be uniquely identified by device (US 01.07.01) | AuthManager |
| Maintain user profile information (US 01.02.01–01.02.04) | UserDB |
| Maintain notification preferences (US 01.04.03) | Notification |
| Maintain history of registered events (US 01.02.03) | Event |
| Browse, search, and filter events (US 01.01.03–01.01.06) | Event |
| Join and leave waiting list (US 01.01.01–01.01.02) | Waitlist |
| Accept or decline event invitations (US 01.05.02–01.05.03) | LotterySystem |
| View lottery results and waiting list info (US 01.05.04–01.05.05) | Waitlist |
| Receive event notifications (US 01.04.01–01.04.02) | Notification |
| Join events via QR code scan (US 01.06.01–01.06.02) | QRCode |
| Post and view comments on events (US 01.08.01–01.08.02) | Comment |

---
## Class- Organizer

| Responsibilities | Collaborators |
|------------------|---------------|
| Create and manage public/private events (US 02.01.01–02.01.02) | Event |
| Invite users to private events (US 02.01.03) | User |
| Set and manage registration period (US 02.01.04) | Event |
| View and manage waiting list (US 02.02.01) | Waitlist |
| View entrant locations (US 02.02.02) | Event |
| Enable/disable geolocation requirement (US 02.02.03) | Event |
| Limit waiting list capacity (US 02.03.01) | Waitlist |
| Upload and update event poster (US 02.04.01–02.04.02) | Event |
| Run lottery and select entrants (US 02.05.02) | LotterySystem |
| Send notifications to selected entrants (US 02.05.01) | Notification |
| Replace cancelled or declined entrants (US 02.05.03) | LotterySystem |
| View selected entrants (US 02.06.01) | Event |
| View cancelled entrants (US 02.06.02) | Event |
| View final enrolled entrants (US 02.06.03) | Event |
| Remove inactive/non-responding entrants (US 02.06.04) | Waitlist |
| Export final enrolled list to CSV (US 02.06.05) | Event |
| Send bulk notifications (US 02.07.01–02.07.03) | Notification |
| Manage event comments (US 02.08.01–02.08.02) | Comment |
| Assign co-organizer roles (US 02.09.01) | User |

---
## Class- Admin

| Responsibilities | Collaborators |
|------------------|---------------|
| Remove events (US 03.01.01) | Event |
| Remove users/profiles (US 03.02.01) | User |
| Remove images (US 03.03.01) | Event |
| Browse events (US 03.04.01) | Event |
| Browse user profiles (US 03.05.01) | User |
| Browse uploaded images (US 03.06.01) | Event |
| Remove organizers (US 03.07.01) | User |
| View notification logs (US 03.08.01) | Notification |
| Act as user or organizer (US 03.09.01) | User |
| Remove inappropriate comments (US 03.10.01) | Comment |

---
## Class- Event

| Responsibilities | Collaborators |
|------------------|---------------|
| Store event details (name, date, location) | Organizer |
| Maintain waiting list of entrants | Waitlist |
| Maintain selected and enrolled entrants | LotterySystem |
| Track registration period (US 02.01.04) | Organizer |
| Store event poster and QR code (US 02.04.01) | QRCode |
| Track event capacity (US 02.03.01) | Waitlist |
| Store and enforce geolocation rules (US 02.02.03) | Organizer |
| Provide event information to users | User |

---
## Class- Waitlist (Management)

| Responsibilities | Collaborators |
|------------------|---------------|
| Add and remove entrants (US 01.01.01–01.01.02) | User |
| Maintain list of entrants | Event |
| Track entrant status (waiting, selected, cancelled) | LotterySystem |
| Support filtering of entrants by status | Event |
| Update entrant status during lottery process | LotterySystem |

---
## Class- LotterySystem

| Responsibilities | Collaborators |
|------------------|---------------|
| Randomly select entrants (US 02.05.02) | Waitlist |
| Replace cancelled or declined entrants (US 02.05.03, 01.05.01) | Waitlist |
| Ensure fair selection process | Event |
| Update entrant status after selection | Waitlist |
| Trigger notifications for results | Notification |

---
## Class- Notification

| Responsibilities | Collaborators |
|------------------|---------------|
| Send win/lose notifications (US 01.04.01–01.04.02) | User |
| Send bulk notifications (US 02.07.01–02.07.03) | Organizer |
| Store notification logs (US 03.08.01) | Admin |
| Manage user notification preferences (US 01.04.03) | User |
| Notify users about event updates and invitations | Event |

---
## Class- NotificationController

| Responsibilities | Collaborators |
|------------------|---------------|
| Handle sending logic for notifications | Notification |
| Route notifications to correct users/groups | Organizer |
| Manage bulk notification actions | Event |

---
## Class- Comment

| Responsibilities | Collaborators |
|------------------|---------------|
| Add and view comments (US 01.08.01–01.08.02) | User |
| Delete comments (US 02.08.01, 03.10.01) | Admin |
| Associate comments with events | Event |
| Store and manage comment data | Event |

---
## Class- QRCode

| Responsibilities | Collaborators |
|------------------|---------------|
| Generate event QR codes (US 02.01.01) | Event |
| Link QR codes to event details | Event |
| Support QR code scanning for event access (US 01.06.01) | User |
| Provide quick access to event registration | Event |

---
## Class- QRScanner

| Responsibilities | Collaborators |
|------------------|---------------|
| Scan QR codes using device camera (US 01.06.01) | User |
| Decode QR data into event ID | QRCode |
| Redirect user to event details page | AppController |

---
## Class- AppController

| Responsibilities | Collaborators |
|------------------|---------------|
| Control application navigation flow | User |
| Handle role-based UI routing (User / Organizer / Admin) | RoleManager |
| Coordinate interactions between system components | Event |
| Trigger notifications and updates across the app | Notification |

---
## Class- RoleManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Assign roles to users (User, Organizer, Admin) | User |
| Support role switching functionality | AppController |
| Enforce role-based permissions | User |
| Validate access control for different features | AppController |

---
## Class- AuthManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Identify user by device (US 01.07.01) | User |
| Manage session state | AppController |
| Authenticate and authorize users | RoleManager |

---
## Class- UserDB (user data layer)

| Responsibilities | Collaborators |
|------------------|---------------|
| Store user profile data | User |
| Retrieve user information | AppController |
| Update user data | User |
| Persist user history and preferences | Notification |

---
## Class- MapService

| Responsibilities | Collaborators |
|------------------|---------------|
| Display entrant locations on a map (US 02.02.02) | Organizer |
| Convert location data into map markers | Event |
| Handle geolocation visualization | Waitlist |

---
## Class- ExportService (CSV)

| Responsibilities | Collaborators |
|------------------|---------------|
| Export final enrolled entrants to CSV (US 02.06.05) | Organizer |
| Format user data (name, email, phone, dates) | Event |
| Generate downloadable/exportable file | Event |

---