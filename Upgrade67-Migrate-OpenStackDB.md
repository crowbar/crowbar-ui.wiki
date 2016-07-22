# Wireframes
### Migrate OpenStack Database
![](https://github.com/crowbar/crowbar-angular/raw/wiki-assets/upgrade67/upgrade_09_upgrade-openstack-database-migrate-01.jpg)

## Annotations
| # | Component | Description |
| -------- | -------- | -------- |
| 1.1.3   | Upgrade Admin Server button  | This button will be enabled by default. Once the user clicks on it, it will be disabled. A spinner will be displayed (see Annotation #1.1.4) if the action takes more than 2 seconds.  |

# Business Rules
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

# Acceptance Criteria
## AC.UPGRADE.DATABASE.MIGRATION.01

# User Stories
- (A list of Trello cards to track the implementation of this page)
