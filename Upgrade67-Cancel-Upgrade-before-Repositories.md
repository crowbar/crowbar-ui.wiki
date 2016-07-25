## Wireframes
### Cancel Upgrade - Confirmation
![Cancel Confirmation](https://github.com/crowbar/crowbar-angular/blob/wiki-assets/upgrade67/step%204a.png)


### Annotations
| # | Component | Description |
| -------- | -------- | -------- |
| 1   | Main UI Section  | This section is covered with a semi-transparent div making interaction with the underlying elements impossible. |
| 2   | Main Control Section  | All elements in this section are disabled.  |
| 3 | Status Section | This section is covered with a semi-transparent div making interaction with the underlying elements impossible. |
| 4 | Confirm Cancellation Modal | When shown, this modal is the only interactive element on the page. It contains information about cancelling the upgrade. The user must select one of the two buttons to proceed. |
| 4.1 | Yes, cancel Upgrade Button | Clicking this button should return the cloud to it's previous state and redirect the page to the crowbar dashboard. |
| 4.2 | No, return to Upgrade Button | Clicking this button returns the user to the previous step at exactly the same state as before. |

## Business Rules
1. Backup Administrator Server page can only be accessed by the Crowbar Administrator.
1. Crowbar Administrator must click on "Yes, cancel Upgrade" button to confirm cancellation.
  1. On click repositories should be checked for SLES SP1 & Cloud 6 Repositories. 
    1. If any check returns failure, the page, upon confirmation, redirects to [Cancel Upgrade after Repositories changed](Upgrade67-Cancel-Upgrade-after-Repositories)
    1. If all checks return success, the page, upon confirmation, redirects to the crowbar dashboard.
      1. The state of the nodes on the admin server is reset.
1. If the Crowbar Administrator clicks on "No, continue Upgrade" the page will redirect to the previous step. The cloud and app will be in the same state as before clicking "Cancel Upgrade".


## Test Cases
### TC.BACKUP.CANCEL.CONFIRM.01
### TC.BACKUP.CANCEL.CONFIRM.02
### TC.BACKUP.CANCEL.CONFIRM.03

## User Stories
- (A list of Trello cards to track the implementation of this page)