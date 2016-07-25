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
2. Crowbar Administrator must successfully run preliminary checks.
3. Preliminary checks for the Upgrade flow consist of:
    1. All maintenance updates available have been successfully installed.
    2. Crowbar sanity network checks (6 different network checks)
    3. If High Availability module is available, its health check pass
    4. There is a free node as large as the largest running node
4. In case of preliminary checks failure, the Crowbar Administrator will be notified
5. In case of preliminary checks failure, the Crowbar Administrator will be able to trigger a new check.
6. "Check Again" button will be enabled at start and disabled when all preliminary checks are successful.
7. "Begin Upgrade" button will be disabled until all preliminary checks are successful.
8. "Begin Upgrade" button will redirect the user to [Backup the Administration Server](Upgrade67-Backup-Administration-Server).
9. If any error occurs when setting the upgrade node-state after the user clicks on the "Begin Upgrade" button:
    1. The upgrade nodes-state will be unset.
    2. The user will be informed of the error in a flash message. 
    3. The "Begin Upgrade" button will stay enabled and the user may start the process again.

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
