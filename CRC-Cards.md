# User

## User

| Responsibilities | Collaborators |
|------------------|---------------|
| Be uniquely identified by device | UserDB |
| Maintain user profile information | UserDB |
| Maintain notification preferences | NotificationController |
| Maintain history of registered events | Event |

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
| Update user profile | UserDB |
| Delete user profile | UserDB |
| Retrieve user information | UserDB |

---

## UserDB

| Responsibilities | Collaborators |
|------------------|---------------|
| Store user profile data | User |
| Update user profile data | User |
| Delete user profile data | User |
| Retrieve user profile data | UserDBConnector |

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
| Leave event waiting list | Event |
| View list of available events | Event |
| Accept event invitation | Event |
| Decline event invitation | Event |
| View number of entrants on waiting list | Event |
| Be selected again if another entrant declines | LotteryController |

---

## Event

| Responsibilities | Collaborators |
|------------------|---------------|
| Store event details | Organizer |
| Maintain waiting list of entrants | Entrant |
| Maintain chosen entrants list | Entrant |
| Maintain cancelled entrants list | Entrant |
| Maintain enrolled entrants list | Entrant |
| Enforce registration period | Organizer |
| Display lottery guidelines | Organizer |

---

## EventListActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display list of events | EventController |
| Filter events by interests and availability | EventController |
| Refresh event list | EventController |

---

## EventDetailsActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display event details | EventController |
| Allow entrant to join or leave waitlist | EventController |
| Display waitlist count | Event |
| Display lottery information | Event |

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
| Handle organizer event updates | Event |
| Trigger lottery selection | LotteryController |
| Update event activities | EventListActivity |

---

## LotteryController

| Responsibilities | Collaborators |
|------------------|---------------|
| Select specified number of entrants | Event |
| Draw replacement entrant when invitation is declined | Event |
| Ensure entrant can be reselected | Event |

---

# SysAdmin

## Organizer

| Responsibilities | Collaborators |
|------------------|---------------|
| Create events | Event |
| Set registration period | Event |
| Enable or disable geolocation requirements | Event |
| Limit number of entrants | Event |
| Upload event posters | Event |
| Update event posters | Event |
| View waiting list | Event |
| View chosen entrants | Event |
| View cancelled entrants | Event |
| View final enrolled entrants | Event |
| Cancel entrants who did not sign up | Event |
| Export enrolled entrants to CSV | Event |

---

## OrganizerEventActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display organizer’s events | EventController |
| Display waiting list | EventController |
| Display chosen entrants | EventController |
| Display cancelled entrants | EventController |
| Display enrolled entrants | EventController |

---

## NotificationController

| Responsibilities | Collaborators |
|------------------|---------------|
| Notify entrants when chosen | User |
| Notify entrants when not chosen | User |
| Notify entrants when invitations are cancelled | User |
| Respect notification opt-out settings | User |

---

## Admin

| Responsibilities | Collaborators |
|------------------|---------------|
| Remove events | Event |
| Remove user profiles | User |
| Remove uploaded images | Event |
| Browse events | Event |
| Browse user profiles | User |
| Review notification logs | NotificationController |
| Remove organizers who violate policies | Organizer |