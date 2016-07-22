## Wireframes
### Upgrade Admin Server
![Upgrade Administration Server](https://github.com/crowbar/crowbar-angular/blob/wiki-assets/upgrade67/step%204.png)

### Annotations
| # | Component | Description |
| -------- | -------- | -------- |
| 1.1.3   | Upgrade Admin Server button  | This button will be enabled by default. Once the user clicks on it, it will be disabled. A spinner will be displayed (see Annotation #1.1.4) if the action takes more than 2 seconds.  |

## Business Rules
1. Upgrade Administration Server page can only be accessed by the Crowbar Administrator.
6. "Upgrade Administration Server" button will be enabled at start and disabled when the Crowbar Administrator clicks on it.
7. "Upgrade Administration Server" button will trigger the Upgrade of the administration sever.
8. Once the Upgrade is completed, the user will be redirected to [Upgrade Database Configuration page](upgrade-database-configuration-page).

## Acceptance Criteria
### AC.UPGRADE.ADMIN.UPGRADE.01

## User Stories
- (A list of Trello cards to track the implementation of this page)