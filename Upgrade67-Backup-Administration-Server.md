## Wireframes
### Backup Administrator Server Page
![Backup Administration Server](https://github.com/crowbar/crowbar-angular/blob/9f1979b5a52569792444b005ea006bdd85583166/upgrade67/step%202.png)

### Annotations
| # | Component | Description |
| --- | -------- | -------- |
| 1   | Backup Section  | This section contains information about the backup and the button to initiate it.  |
| 1.1   | Create Backup button  | This button will be always enabled. When the user clicks on it a database backup will be created. A spinner will be displayed (see Annotation #1.1.4) if the action takes more than 2 seconds.  |
| 2   | Main Control Section  | This section contains the "Next" and "Cancel" buttons which control the main flow of the wizard.  |
| 2.1   | Cancel Button  | This button is always enabled although styled differently than other buttons. It cancels the current process and returns the cloud to the state before starting the upgrade.  |
| 2.2   | Next Button  | This button will be disabled by default until a backup is created. When the user clicks on it, the user will be redirected to [Administration Server Repository Checks Page](Upgrade67-Administration-Server-Repository-Checks).  |
| 3 | Status Section | This section shows the overall status and current step of the upgrade process. |
| 3.1 | Status Item | All steps necessary to upgrade the cloud is displayed here. The current step is displayed to the user. No user interaction is possible. |



## Business Rules

## Acceptance Criteria
### AC.UPGRADE.LANDING.01
### AC.UPGRADE.LANDING.02
### AC.UPGRADE.LANDING.03

## User Stories
- (A list of Trello cards to track the implementation of this page)