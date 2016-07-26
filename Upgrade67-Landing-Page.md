## User Stories

**Legend:** 
* "I" = "Crowbar Administrator"
* "System" = "Angular App", "Crowbar" or "Sinatra App"


### Primary
1. I need to prepare my cloud 6 for upgrading to cloud 7 and the system presents me with a list.
1. I prepare my system according to the list presented by the system and initiate an action to recheck my cloud 6's availability for upgrade.
1. The system checks my cloud 6, all checks pass, and the action to proceed is enabled.
1. I initiate the action to proceed to [Backup the Administration Server page](Upgrade67-Backup-Administration-Server).

### Secondary
1. I need to prepare my cloud 6 for upgrading to cloud 7 and the system presents me with a list.
1. I prepare my system according to the list presented by the system and initiate an action to recheck my cloud 6's availability for upgrade.
1. The system checks my cloud 6 and presents with me a list of measures remaining be taken.
1. Repeat last two steps at least 2 more times.
1. User seeks the help of support.

### Acceptance Criteria
1. The system presents a list of steps necessary to proceed with the upgrade from cloud 6 to 7 and their status.
1. The system has a mechanism to check the status of these items which can be initiated by the user multiple times.
1. When all items pass the check, the system allows the user to proceed to [Backup the Administration Server page](Upgrade67-Backup-Administration-Server).

## Wireframes
### Landing Page - Preliminary Checks
![Preliminary Checks](https://github.com/crowbar/crowbar-angular/blob/wiki-assets/upgrade67/step%201.png)
### Landing Page - Checks Complete
![Checks Complete](https://github.com/crowbar/crowbar-angular/blob/wiki-assets/upgrade67/step%201a.png)

## Annotations
| # | Component | Description |
| --- | -------- | -------- |
| 0 | Introduction Section | Introduces the upgrade process. Includes a list of requirements to be met in order to pass the preliminary checks and a warning that any manual changes to the cloud could lead to cloud, workload or data loss. |
| 1   | Preliminary Check Section  | Contains a status list of the preliminary checks, and a "Check" button |
| 1.1   | Preliminary Check Item   | Name of the Preliminary Check and it status.  |
| 1.2   | Check Button  | Enabled by default, once the user clicks this button, it will be disabled and a spinner will be displayed if the action takes more than 2 seconds. This button will be re-enabled if any preliminary check failed.  |
| 2   | Begin Upgrade Button   | This button will be enabled when the preliminary checks all return success. When clicked, the [Backup Administration Server page](Upgrade67-Backup-Administration-Server) will be displayed.  |

## Business Rules
1. Upgrade process flow can only be accessed by the Crowbar Administrator.
1. Crowbar Administrator must successfully run preliminary checks.
1. Preliminary checks for the Upgrade flow consist of:
  1. All maintenance updates available have been successfully installed.
  1. Crowbar sanity network checks (6 different network checks)
  1. If High Availability module is available, its health check pass
  1. There is a free node as large as the largest running node
1. "Check" button is enabled by default.
1. "Check" button is disabled when all preliminary checks are successful.
1. "Begin Upgrade" button is disabled until all preliminary checks are successful.
1. "Begin Upgrade" button changes the status of the nodes to "upgrade".
1. When clicked, "Begin Upgrade" button redirects the user to [Backup the Administration Server page](Upgrade67-Backup-Administration-Server).
1. In case of preliminary checks failure, the Crowbar Administrator is notified.
1. In case of preliminary checks failure, the Crowbar Administrator is able to trigger a new check.
1. In case of failure when setting the upgrade node-state button:
  1. The upgrade nodes-state is reverted.
  1. The user is notified. 
  1. The Crowbar Administrator remains on the current Landing page.
1. The current repository information will be retrieved and stored in case of cancelling upgrade.

## Test Cases
### TC.UPGRADE.LANDING.01
1. Given I am Crowbar Administrator
2. And I have a SUSE OpenStack Cloud 6
3. And I have all maintenance updates installed
4. And I have a healthy High Availability module
5. And I have a healthy network on Crowbar
0. And I have a free node as large as the largest running node
6. And I navigate to the Upgrade Flow
7. And I see Begin Upgrade button disabled
8. When I click on Run Checks button
9. Then I will not see error messages
10. And I will see Begin Upgrade button enabled

### TC.UPGRADE.LANDING.02
### TC.UPGRADE.LANDING.03

## User Stories
- (A list of Trello cards to track the implementation of this page)
