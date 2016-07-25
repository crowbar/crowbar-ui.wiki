## Wireframes
### Upgrade Admin Server
![Upgrade Administration Server](https://github.com/crowbar/crowbar-angular/blob/wiki-assets/upgrade67/step%204.png)

### Annotations
| # | Component | Description |
| -------- | -------- | -------- |
| 1 | Upgrade Section | This section contains information about upgrading the administration server as well as a button to trigger the upgrade. 
| 1.1   | Upgrade Admin Server button  | This button will be enabled by default. Once the user clicks on it, it will be disabled. A spinner will be displayed if the action takes more than 2 seconds. The "Cancel Upgrade" button will be disabled after clicking the "Upgrade Admin Server" button. |
| 2   | Main Control Section  | This Section contains the "Next" and "Cancel Upgrade" buttons which control the main flow of the wizard.  |
| 2.1   | Cancel Upgrade Button  | This button is enabled until the user clicks on "Upgrade Admin Server" button. When clicked repository checks for SLES SP1 & Cloud 6 repositories are run. If any check returns any failure, the page redirects to [Cancel Upgrade after Repositories changed](Upgrade67-Cancel-Upgrade-after-Repositories). If all checks return success the page redirects to [Cancel Upgrade before Repositories changed](Upgrade67-Cancel-Upgrade-before-Repositories)  |
| 2.2   | Next Button  | This button will be disabled by default until the administration server has been successfully updated. When the user clicks on it, the user will be redirected to [create a, or connect to, a PostrGresDB](Upgrade67-Create-or-Connect-To-PostgreSQL-Database).  |
| 3 | Status Section | This section shows the overall status and current step of the upgrade process. |
| 3.1 | Status Item | All steps necessary to upgrade the cloud are displayed here. The current step is displayed to the user. No user interaction is possible. |

## Business Rules
1. Upgrade Administration Server page can only be accessed by the Crowbar Administrator.
6. "Upgrade Administration Server" button will be enabled at start and disabled when the Crowbar Administrator clicks on it.
7. "Upgrade Administration Server" button will trigger the Upgrade of the administration server and disable the "Cancel Upgrade" button.
8. Once the Upgrade is completed, the user will be redirected to [create a, or connect to, a PostrGresDB](Upgrade67-Create-or-Connect-To-PostgreSQL-Database).
9. Clicking the "Cancel Upgrade" button runs repository checks for SLES SP1 & Cloud 6 repositories
  1. If any check returns failure, the page redirects to [Cancel Upgrade after Repositories changed](Upgrade67-Cancel-Upgrade-after-Repositories). 
  1. If all checks return success the page redirects to [Cancel Upgrade before Repositories changed](Upgrade67-Cancel-Upgrade-before-Repositories).

## Test Cases
### TC.UPGRADE.ADMIN.UPGRADE.01

## User Stories
- (A list of Trello cards to track the implementation of this page)