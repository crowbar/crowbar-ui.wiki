STEP 7



## Wireframes
### Add-On Product Repository Checks Page - Pre Checks State
![AddOn Product Repository Checks](https://github.com/crowbar/crowbar-angular/blob/wiki-assets/upgrade67/step%207.png)
### Add-On Product Repository Checks Page - Post Checks  State
![AddOn Product Repository Checks](https://github.com/crowbar/crowbar-angular/blob/wiki-assets/upgrade67/step%207a.png)

### Annotations
| # | Component | Description |
| -------- | -------- | -------- |
| 1   | Add-On Product Repository check section  | Add-On Product Repository checks container that inform the user what requirements needs to be met before moving forward with the upgrade process |
| 1.1   | Add-On Product Repository item   | Name of the Preliminary check  |
| 1.2   | Check Again button  | This button will be enabled by default. Once the user clicks on it, it will be disabled. A spinner will be displayed (see Annotation #1.1.4) if the action takes more than 2 seconds. The button will be enabled if any preliminary check failed.  |
| 2   | Main Control Area  | This area contains the "Next" button which controls the main flow of the wizard.  |
| 2.1   | Next Button  | This button will be disabled by default until the repository checks returns success. When the user clicks on it, the user will be redirected to [Upgrade the Administration Server](Upgrade67-Administration-Server).  |
| 3 | Status Section | This section shows the overall status and current step of the upgrade process. |
| 3.1 | Status Item | All steps necessary to upgrade the cloud is displayed here. The current step is displayed to the user. No user interaction is possible. |

## Business Rules
1. Upgrade Administration Server Repositories Checks page can only be accessed by the Crowbar Administrator.
2. Crowbar Administrator must successfully run  administration server repositories checks.
3.  Administration server repositories checks for the Upgrade flow consist on:
    1. SP2 repositories are in place
4. In case of  administration server repositories checks failure, the Crowbar Administrator will be notified
5. In case of  administration server repositories checks failure, the Crowbar Administrator will be able to trigger a new check.
6. "Check Again" button will be enabled at start and disabled when all administration server repositories checks pass successfully.
7. "Next" button will be disabled at start, and until all administration server repositories checks pass successfully.
8. "Next" button will redirect the user to [Upgrade Administration Server page](Upgrade67-Administration-Server).

## Acceptance Criteria
### AC.UPGRADE.ADMIN.REPOS.CHECK.01
### AC.UPGRADE.ADMIN.REPOS.CHECK.02
### AC.UPGRADE.ADMIN.REPOS.CHECK.03

## User Stories
- (A list of Trello cards to track the implementation of this page)