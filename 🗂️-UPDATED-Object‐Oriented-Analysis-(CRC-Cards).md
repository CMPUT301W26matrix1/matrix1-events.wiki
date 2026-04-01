## Class- User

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