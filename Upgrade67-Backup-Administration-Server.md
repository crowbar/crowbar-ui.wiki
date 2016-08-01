## Wireframes
### Backup Administration Server Page
![Backup Administration Server](https://github.com/crowbar/crowbar-angular/blob/wiki-assets/upgrade67/step%202.png)

### Annotations
| # | Component | Description |
| --- | -------- | -------- |
| 1   | Backup Section  | This section contains information about the backup and the button to initiate it.  |
| 1.1   | Create & Download Backup button  | This button is always enabled. When the user clicks on it a backup will be created with a unique name. A spinner will be displayed if the action takes more than 2 seconds.  |
| 2   | Main Control Section  | This section contains the "Next" and "Cancel Upgrade" buttons which control the main flow of the wizard.  |
| 2.1   | Cancel Upgrade Button  | This button is always enabled although styled differently than other buttons. When clicked run repository checks for for SLES SP1 & Cloud 6 repositories. If any check returns failure, the page redirects to [Cancel Upgrade after Repositories changed](Upgrade67-Cancel-Upgrade-after-Repositories). If all checks return success the page redirects to [Cancel Upgrade before Repositories changed](Upgrade67-Cancel-Upgrade-before-Repositories) |
| 2.2   | Next Button  | This button will be disabled by default until a backup is created. This button redirects the user to [Administration Server Repository Checks Page](Upgrade67-Administration-Server-Repository-Checks).  |
| 3 | Status Section | This section shows the overall status and current step of the upgrade process. |
| 3.1 | Status Item | All steps necessary to upgrade the cloud is displayed here. The current step is displayed to the user. No user interaction is possible. |

## High Definition Mockups
![Hi-Def Comp of Backup step](https://github.com/crowbar/crowbar-angular/blob/wiki-assets/upgrade67/backup-comp.png)

## Business Rules
1. Backup Administrator Server page can only be accessed by the Crowbar Administrator.
1. Crowbar Administrator must create a backup of the Administration Server.
1. The "Create & Download Backup" button is always enabled
1. When "Create & Download Backup" button is clicked, a new backup of the Administration Server is created in a gzip tar format.
1. Multiple backup files can be created.
1. The backup file is created with a unique file name.
1. The backup file, once created, is stored in the Administration Server.
1. A download of the backup file is being triggered once it's created.
1. The "Next" button is disabled by default and is enabled once the first backup is completed.
1. When the Crowbar Administrator clicks on "Next" button, he will be redirected to [Administration Server Repository Checks Page](Upgrade67-Administration-Server-Repository-Checks).
1. The "Cancel Upgrade" button is always enabled. Upon click SLES SP1 & Cloud 6 repository checks will be run
  1. If any check returns success, the page redirects to [Cancel Upgrade after Repositories changed](Upgrade67-Cancel-Upgrade-after-Repositories). 
  1. If all checks return failure the page redirects to [Cancel Upgrade before Repositories changed](Upgrade67-Cancel-Upgrade-before-Repositories).

## Test Cases
### TC.UPGRADE.ADMIN.BACKUP.01
### TC.UPGRADE.ADMIN.BACKUP.02
### TC.UPGRADE.ADMIN.BACKUP.03

## User Stories
- (A list of Trello cards to track the implementation of this page)