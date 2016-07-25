## Wireframes
### Admin Repository Checks Page - Pre Checks State
![Administration Server Repository Checks Pre State](https://github.com/crowbar/crowbar-angular/blob/wiki-assets/upgrade67/step%203.png)
### Admin Repository Checks Page - Post Checks State
![Administration Server Repository Checks Post State](https://github.com/crowbar/crowbar-angular/blob/wiki-assets/upgrade67/step%203a.png)


### Annotations
| # | Component | Description |
| -------- | -------- | -------- |
| 1   | Administration Server Repository Check Section  | This section informs the user what requirements needs to be met before moving forward with the upgrade process. |
| 1.1   | Administration Server Repository Item   | Name of the Administration Server Repository Item and Status.  |
| 1.2   | Check Again Button  | This button will be enabled by default. Once the user clicks on it, it will be disabled. A spinner will be displayed if the action takes more than 2 seconds. When the action is finished the spinner will no longer  be shown. The button will be re-enabled if any repository checks fail.  |
| 2 | Main Control Area  | This area contains the "Next" and "Cancel Upgrade" buttons which control the main flow of the wizard. |
| 2.1 | Cancel Upgrade Button|   This button is always enabled although styled differently than other buttons. When clicked run repository checks for SLES SP1 & Cloud 6 repositories. If any check returns any failure, the page redirects to [Cancel Upgrade after Repositories changed](Upgrade67-Cancel-Upgrade-after-Repositories). If all checks return success the page redirects to [Cancel Upgrade before Repositories changed](Upgrade67-Cancel-Upgrade-before-Repositories)  |
| 2.2   | Next Button  | This button will be disabled by default until the repository checks return success. When the user clicks on it, the user will be redirected to [Upgrade the Administration Server](Upgrade67-Administration-Server).  |
| 3 | Status Section | This section shows the overall status and current step of the upgrade process. |
| 3.1 | Status Item | All steps necessary to upgrade the cloud are displayed here. The current step is displayed to the user. No user interaction is possible. |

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
9. The "Cancel Upgrade" button is always enabled. Upon click repository checks will be run for for SLES SP1 & Cloud 6 repositories
  1. If any check returns failure, the page redirects to [Cancel Upgrade after Repositories changed](Upgrade67-Cancel-Upgrade-after-Repositories). 
  1. If all checks return success the page redirects to [Cancel Upgrade before Repositories changed](Upgrade67-Cancel-Upgrade-before-Repositories).

## Test Cases
### TC.UPGRADE.ADMIN.REPOS.CHECK.01
### TC.UPGRADE.ADMIN.REPOS.CHECK.02
### TC.UPGRADE.ADMIN.REPOS.CHECK.03

## User Stories
- (A list of Trello cards to track the implementation of this page)