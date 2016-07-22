# Wireframes
### Upgrade Nodes
![Upgrade Nodes](https://github.com/crowbar/crowbar-angular/blob/wiki-assets/upgrade67/step%208.png)

## Annotations
| # | Component | Description |
| -------- | -------- | -------- |
| 1.1.3   | Upgrade Admin Server button  | This button will be enabled by default. Once the user clicks on it, it will be disabled. A spinner will be displayed (see Annotation #1.1.4) if the action takes more than 2 seconds.  |

# Business Rules
1. Upgrade Node page can only be accessed by the Crowbar Administrator.
1. The Crowbar Administrator is able to see the current step he's on of the Upgrade Flow
1. "Finish Non-Disruptive Upgrade" button is enabled default.
1. When Crowbar Administrator clicks on "Finish Non-Disruptive Upgrade" button the Final Upgrade Process will be triggered.
1. Final Upgrade Process consists on the following steps:
    1. Upgrade Control Nodes
    1. Upgrade Compute Nodes
    1. Re-apply Barclamps configuration
1. Crowbar Administrator can see the actual status of Final Upgrade Process.
1. "Finish" button is disabled by default and will be enabled once Final Upgrade Process is completed successfully.
1. Crowbar Administrator will be redirected to Crowbar Dashboard page when click on "Finish" button.
1. Crowbar Administrator will be notified of any error during occurring during the Final Upgrade Process.

# Acceptance Criteria
## AC.UPGRADE.NODES.SUCCESS.01
## AC.UPGRADE.NODES.ERROR.01

# User Stories
- (A list of Trello cards to track the implementation of this page)
