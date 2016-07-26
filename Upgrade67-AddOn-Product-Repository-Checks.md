## Wireframes
### Add-On Product Repository Checks Page - Pre Checks State
![AddOn Product Repository Checks](https://github.com/crowbar/crowbar-angular/blob/wiki-assets/upgrade67/step%207.png)
### Add-On Product Repository Checks Page - Post Checks  State
![AddOn Product Repository Checks](https://github.com/crowbar/crowbar-angular/blob/wiki-assets/upgrade67/step%207a.png)

### Annotations
| # | Component | Description |
| -------- | -------- | -------- |
| 1   | Add-On Product Repositories Check Section  | Add-On Product Repository informs the user which requirements need to be met before moving forward with the upgrade process |
| 1.1   | Add-On Product Repository Item   | Name of the Add-On Product Repository Item and Status  |
| 1.2   | Check Again button  | This button will be enabled by default. Once the user clicks on it, it will be disabled. A spinner will be displayed if the action takes more than 2 seconds. The button will be enabled if any Add-On Product Repository Item fails.  |
| 2   | Main Control Area  | This area contains the "Next" button which controls the main flow of the wizard.  |
| 2.1   | Next Button  | This button will be disabled by default until the repository checks return success. When the user clicks on it, the user will be redirected to [Migrate OpenStack Database page](Upgrade67-Migrate-OpenStackDB).  |
| 3 | Status Section | This section shows the overall status and current step of the upgrade process. |
| 3.1 | Status Item | All steps necessary to upgrade the cloud is displayed here. The current step is displayed to the user. No user interaction is possible. |

## Business Rules
1. Upgrade Add-On Product Repositories Checks page can only be accessed by the Crowbar Administrator.
2. Crowbar Administrator must successfully run  administration server repositories checks.
3.  Add-On Product Repositories checks for the Upgrade flow consist on:
    1. SP2 repositories are in place
4. In case of  Add-On Product Repositories checks failure, the Crowbar Administrator will be notified
5. In case of  Add-On Product Repositories checks failure, the Crowbar Administrator will be able to trigger a new check.
6. "Check Again" button will be enabled at start and disabled when all administration server repositories checks pass successfully.
7. "Next" button will be disabled at start, and until all administration server repositories checks pass successfully.
8. "Next" button will redirect the user to [Migrate OpenStack Database page](Upgrade67-Migrate-OpenStackDB).

## Test Cases
### TC.UPGRADE.ADMIN.REPOS.CHECK.01
### TC.UPGRADE.ADMIN.REPOS.CHECK.02
### TC.UPGRADE.ADMIN.REPOS.CHECK.03

## User Stories
- (A list of Trello cards to track the implementation of this page)