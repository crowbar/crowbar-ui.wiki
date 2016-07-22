

## Wireframes
### Upgrade Database Configuration - Connect to or Create Database
![Create a Postgres DB](https://github.com/crowbar/crowbar-angular/blob/wiki-assets/upgrade67/step%205.png)
### Upgrade Database Configuration - Existing Database
![Connect to a Postgres DB](https://github.com/crowbar/crowbar-angular/blob/wiki-assets/upgrade67/step%205a.png)

### Annotations
| # | Component | Description |
| -------- | -------- | -------- |
| 1.1.3   | Upgrade Admin Server button  | This button will be enabled by default. Once the user clicks on it, it will be disabled. A spinner will be displayed (see Annotation #1.1.4) if the action takes more than 2 seconds.  |

## Business Rules
1. Upgrade Database Configuration page can only be accessed by the Crowbar Administrator.
2. Crowbar Administrator must specify a Postgres database for Crowbar to connect with, either by creating a new one or specifying an existing one.
3. "Create a new Postgres DB" button will be enabled and selected by default.
4. "Connect to an existing Postgres DB" button will be enabled and unselected by default.
5. "Create a new Postgres DB" and "Connect to an existing Postgres DB" buttons are mutually exclusive.
6. "Username" field will be displayed on all cases and needs to meet the following restrictions:
    1. Required
    1. Minimum length: 4 characters
    2. Maximum length: 250 characters
    3. Only Alphanumeric characters are allowed
7. "Password" field will be displayed on all cases and needs to meet the following restrictions:
    1. Required
    1. Minimum length: 4 characters
    2. Maximum length: 250 characters
    3. Only Alphanumeric characters are allowed (Special characters? Encoding? UTF-8?)
8. "Table Prefix" field will be displayed "Connect to an existing Postgres DB" is selected and needs to meet the following restrictions:
    1. Required
    1. Minimum length: 4 characters
    2. Maximum length: 250 characters
    3. Only Alphanumeric characters are allowed (Special characters? Encoding? UTF-8?)
9. "Server IP Address" field will be displayed on all cases and needs to meet the following restrictions:
    1. Required
    1. Minimum length: 7 characters
    2. Maximum length: 15 characters
    3. Only numbers and period characters are allowed (IPv6? Hostnames?)
10. "Next" button is disabled by default and enabled once all form fields meets their specified requirements and restrictions.
11. "Next" button will trigger the Database creation if "Create a new Postgres DB" button is selected.
12. "Next" button will trigger the Database connection if "Connect to an existing Postgres DB" button is selected.
13. Once the Database connection or creation is completed, the user will be redirected to [Migrate OpenStack Database page](upgrade-migrate-openstack-database-page).
14.  Validation errors will be notified to the Crowbar Administrator after he clicks on the "Next" button and whenever a form field doesn't meet all specified restrictions.
15.  Backend problems will be notified to the Crowbar Administrator after he clicks on the "Next" button. 

## Acceptance Criteria
### AC.UPGRADE.DATABASE.NEW.01
### AC.UPGRADE.DATABASE.EXISTING.01

## User Stories
- (A list of Trello cards to track the implementation of this page)