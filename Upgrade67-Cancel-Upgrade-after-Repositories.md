## Wireframes
### Admin Repository Checks Page - Post Checks State - Cancel Upgrade
![Admin Repository Checks Page - Post Checks State - Cancel Confirmation](https://github.com/crowbar/crowbar-angular/blob/wiki-assets/upgrade67/step%204a.png)
### Admin Repository Checks Page - Post Checks State - Cancel Upgrade
![Admin Repository Checks Page - Post Checks State - Cancel Upgrade](https://github.com/crowbar/crowbar-angular/blob/wiki-assets/upgrade67/step%203b.png)

### Annotations
| # | Component | Description |
| -------- | -------- | -------- |
| 1   | Administration Server Repository Check Section  | This section informs the user what requirements needs to be met before cancelling the upgrade process. |
| 1.1   | Administration Server Repository Item   | Name of the Administration Server Repository Item and Status.  |
| 1.2   | Check Button  | This button will be enabled by default. Once the user clicks on it, it will be disabled. A spinner will be displayed if the action takes more than 2 seconds. The button will be re-enabled if any repository checks fail.  |
| 2 | Main Control Area  | This area contains the "Next" and "Cancel" buttons which control the main flow of the wizard. |
| 3 | Status Section | When cancelling the upgrade process the Status Section is only slightly visible as cancelling it out of scope of the upgrade. |
| 4 | Confirm Cancellation Modal | When shown, this modal is the only interactive element on the page. It contains information about cancelling the upgrade. The user must select one of the two buttons to proceed. |
| 4.1 | Yes, cancel Upgrade Button | Clicking this button should return the cloud to it's previous state and redirect the page to the crowbar dashboard. |
| 4.2 | No, return to Upgrade Button | Clicking this button returns the user to the previous step at exactly the same state as before. |
| 5   | Main Control Area  | This area contains the "Return to SUSE OpenStack Cloud 6" button.  |
| 5.1   | Return to SUSE OpenStack Cloud 6" Button  | This button will be disabled by default until the repository checks return success. When the user clicks on this button the page will redirect to the crowbar dashboard.  |


## Business Rules
1. Upgrade Administration Server Repositories Checks page can only be accessed by the Crowbar Administrator.
2. Crowbar Administrator must successfully run administration server repositories checks.
3.  Administration server repositories checks for the Cancellation flow consist of:
  1. SP1 repositories are in place
  1. Cloud 6 repositories are in place  
4. In case of administration server repositories checks failure, the Crowbar Administrator will be notified
5. In case of administration server repositories checks failure, the Crowbar Administrator will be able to trigger a new check.
6. "Check Again" button will be enabled at start and disabled when all administration server repositories checks pass successfully.
7. "Return to SUSE OpenStack Cloud 6" button will be disabled at start and enabled when all administration server repositories checks pass successfully.
8. "Return to SUSE OpenStack Cloud 6" button will redirect the user to the crowbar dashboard.

## Test Cases
### TC.UPGRADE.ADMIN.REPOS.CANCEL.CHECK.01
### TC.UPGRADE.ADMIN.REPOS.CANCEL.CHECK.02
### TC.UPGRADE.ADMIN.REPOS.CANCEL.CHECK.03

## User Stories
- (A list of Trello cards to track the implementation of this page)