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
| 2   | Main Control Area  | This area contains the "Return to SUSE OpenStack Cloud 6" button.  |
| 2.1   | Return to SUSE OpenStack Cloud 6" Button  | This button will be disabled by default until the repository checks return success. When the user clicks on this button the page will redirect to the crowbar dashboard.  |
| 3 | Status Section | When cancelling the upgrade process the Status Section is only slightly visible as cancelling it out of scope of the upgrade. |


## Business Rules
1. Crowbar Administrator must click on "Yes, cancel Upgrade" button to confirm cancellation.
1. "Yes, cancel Upgrade" button will redirect the user to the crowbar dashboard.
1. If the Crowbar Administrator clicks on "No, continue Upgrade" the page will redirect to the previous step.
## Test Cases
### TC.UPGRADE.ADMIN.REPOS.CANCEL.CONFIRM.01
### TC.UPGRADE.ADMIN.REPOS.CANCEL.CONFIRM.02
### TC.UPGRADE.ADMIN.REPOS.CANCEL.CONFIRM.03

## User Stories
- (A list of Trello cards to track the implementation of this page)