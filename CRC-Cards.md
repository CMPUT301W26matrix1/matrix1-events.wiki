# User

## User

| Responsibilities | Collaborators |
|------------------|---------------|
| Be uniquely identified by device | UserDB |
| Maintain user profile information | Event  |
| Maintain notification preferences | NotificationController |
| Maintain history of registered events |       |

---

## UserActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display user profile information | UserController |
| Display user’s registered events | EventController |
| Launch activity to edit user profile | UserEditActivity |

---

## UserEditActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display current user profile | UserDB |
| Receive user input to update profile | UserController |
| Confirm profile updates | User |

---

## UserController

| Responsibilities | Collaborators |
|------------------|---------------|
| Create user profile | UserDB |
| Update user profile |        |
| Delete user profile |        |
| Retrieve user information |       |

---

## UserDB

| Responsibilities | Collaborators |
|------------------|---------------|
| Store user profile data | User |
| Update user profile data | UserDBConnector |
| Delete user profile data |     |
| Retrieve user profile data |                |

---

## UserDBConnector

| Responsibilities | Collaborators |
|------------------|---------------|
| Connect to backend database | UserDB |

---

# Event

## Entrant

| Responsibilities | Collaborators |
|------------------|---------------|
| Join event waiting list | Event |
| Leave event waiting list | LotteryController |
| View list of available events |       |
| Accept event invitation |       |
| Decline event invitation |       |
| View number of entrants on waiting list |       |
| Be selected again if another entrant declines |                   |

---

## Event

| Responsibilities | Collaborators |
|------------------|---------------|
| Store event details | Organizer |
| Maintain waiting list of entrants | Entrant |
| Maintain chosen entrants list |         |
| Maintain cancelled entrants list |         |
| Maintain enrolled entrants list |         |
| Enforce registration period |           |
| Display lottery guidelines |           |

---

## EventListActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display list of events | EventController |
| Filter events by interests and availability |                 |
| Refresh event list |                 |

---

## EventDetailsActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display event details | EventController |
| Allow entrant to join or leave waitlist | Event |
| Display waitlist count |       |
| Display lottery information |       |

---

## QRCode

| Responsibilities | Collaborators |
|------------------|---------------|
| Generate QR code for event | Event |
| Display event details via QR code | EventDetailsActivity |
| Allow entrant sign-up via QR scan | Entrant |

---

## EventController

| Responsibilities | Collaborators |
|------------------|---------------|
| Handle entrant event actions | Event |
| Handle organizer event updates | EventListActivity |
| Trigger lottery selection | LotteryController |
| Update event activities |                   |

---

## LotteryController

| Responsibilities | Collaborators |
|------------------|---------------|
| Select specified number of entrants | Event |
| Draw replacement entrant when invitation is declined |      |
| Ensure entrant can be reselected |       |

---

# SysAdmin

## Organizer

| Responsibilities | Collaborators |
|------------------|---------------|
| Create events | Event |
| Set registration period |       |
| Enable or disable geolocation requirements |       |
| Limit number of entrants |       |
| Upload event posters |       |
| Update event posters |       |
| View waiting list |       |
| View chosen entrants |       |
| View cancelled entrants |       |
| View final enrolled entrants |       |
| Cancel entrants who did not sign up |       |
| Export enrolled entrants to CSV |        |

---

## OrganizerEventActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display organizer’s events | EventController |
| Display waiting list |                 |
| Display chosen entrants |                |
| Display cancelled entrants |                 |
| Display enrolled entrants |                 |

---

## NotificationController

| Responsibilities | Collaborators |
|------------------|---------------|
| Notify entrants when chosen | User |
| Notify entrants when not chosen |      |
| Notify entrants when invitations are cancelled |      |
| Respect notification opt-out settings |      |

---
## Admin

| Responsibilities | Collaborators |
|------------------|---------------|
| Remove events | Event |
| Remove user profiles | User |
| Remove uploaded images | NotificationController |
| Browse events | Organizer |
| Browse user profiles |      |
| Review notification logs |                        |
| Remove organizers who violate policies |           |
