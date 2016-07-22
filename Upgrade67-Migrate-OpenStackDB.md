## Wireframes
### Migrate OpenStack Database
![Migrate OpenStack Database](https://github.com/crowbar/crowbar-angular/blob/wiki-assets/upgrade67/step%206.png)


### Annotations
| # | Component | Description |
| -------- | -------- | -------- |
| 1 | Migrating OpenStack DB Section | This section explains that services will be stopped and that the database will be migrated when the user clicks on the button. |
| 1.1   | Migrate OpenStack Database Button  | This button will be enabled by default. Once the user clicks on it, it will be disabled. A spinner will be displayed if the action takes more than 2 seconds. The button will be enabled if any preliminary check failed. |
| 1.2   | Database creation or connection input fields  | Collects the data necessary to either create a database or connect to one.   |
| 2   | Main Control Area  | This area contains the "Next" and "Cancel" buttons which control the main flow of the wizard.  |
| 2.1   | Cancel Button  | This button is always enabled although styled differently than other buttons. It cancels the current process and returns the cloud to the state before starting the upgrade.  |
| 2.2   | Next Button  | This button will be disabled by default until a backup is created. When the user clicks on it, the user will be redirected to [Migrate OpenStack Database page](Upgrade67-Migrate-OpenStackDB) |
| 3 | Status Section | This section shows the overall status and current step of the upgrade process. |
| 3.1 | Status Item | All steps necessary to upgrade the cloud is displayed here. The current step is displayed to the user. No user interaction is possible.

## Business Rules
1. Migrate OpenStack Database page can only be accessed by the Crowbar Administrator.
3. "Migrate OpenStack Database" button is enabled by default.
3. When Crowbar Administrator clicks on "Migrate OpenStack Database" button the OpenStack migration will be triggered.
4. OpenStack Database Migration consist on the following steps:
    1. Stop OpenStack Services
    2. Create OpenStack Database Backup
    3. Migrate OpenStack Database (Needs clarification!)
5. Crowbar Administrator can see the actual status of OpenStack Database Migration process.
6. "Next" button is disabled by default and will be enabled once OpenStack Database Migration is completed successfully.
7. Crowbar Administrator will be redirected to [Upgrade Nodes page](Upgrade67-Nodes) when click on "Next" button.
8. Crowbar Administrator will be notified of any error during occurring during the OpenStack Database Migration process. 

## Test Cases
### TC.UPGRADE.DATABASE.MIGRATION.01

## User Stories
- (A list of Trello cards to track the implementation of this page)
