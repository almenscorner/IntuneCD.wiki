## Introduction

IntuneCD or, Intune Continuous Delivery as it stands for is a Python package that is used to back up, update and document configurations in Intune. It was created with running it from a CI/CD pipeline in mind. Using this approach we get complete history of which configurations have been changed and what setting has been changed.

The main function is to back up configurations from Intune to a Git repository from a DEV environment and if any configurations has changed, push them to PROD Intune environment.

## Change flow
When running IntuneCD in a pipeline with a Git repo, the flow of backing up and updating configurations looks like this:

```mermaid
flowchart LR
    A[Change in DEV] --> B[Backup pipeline] --> C[Git repo] --> D{Change Approved?};
    D -- Yes --> E[Update pipeline] --> F[PROD];
    D -- No --> G[End];
```

Above, it is assumed that the main branch of the repository is protected so that a Pull Request is required for the changes to be merged into the main branch from the backup pipeline. If the change is approved and merged, the update pipeline will automatically run and push the changed to the PROD environment. If not approved, no change will be pushed.

## Supported configurations

| Payload                              |   Back up   | Update  | Document |   Create    | Remove      | Notes                                                                                                                                                     |
|--------------------------------------|:-----------:|:-------:|:--------:|:-----------:|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| Apple Push Notification              |   :tada:    |         |  :tada:  |             |             |                                                                                                                                                           |
| Apple Volume Purchase Program tokens |   :tada:    |         |  :tada:  |             |             |                                                                                                                                                           |
| Application Configuration Policies   |   :tada:    | :tada:  |  :tada:  |   :tada:    | :tada:      |                                                                                                                                                           |
| Application Protection Policies      |   :tada:    | :tada:  |  :tada:  |   :tada:    | :tada:      |                                                                                                                                                           | 
| Applications                         |   :tada:    |         |  :tada:  |             |             |                                                                                                                                                           |
| Compliance Policies                  |   :tada:    | :tada:  |  :tada:  |   :tada:    | :tada:      |                                                                                                                                                           |
| Conditional Access                   |   :tada:    | :tada:  |  :tada:  |   :tada:    | :tada:      | Assignments are not updated currently                                                                                                                     |
| Device Categories                  |   :tada:    | :tada:  |  :tada:  |   :tada:    | :tada:      |
| Device Configurations                |   :tada:    | :tada:  |  :tada:  |   :tada:    | :tada:      | For custom macOS and iOS configurations,<br />mobileconfigs are backed up                                                                                  |
| Device Management Settings           |   :tada:    | :tada:* |  :tada:  |             |             | Interactive authentication is currently required to update these settings                                                                                 |
| Group Policy Configurations          |   :tada:    | :tada:  |  :tada:  |   :tada:    | :tada:      | For custom ADMX, the presentation value will not be added when creating the configuration                                                                 |
| Enrollment profiles                  | :tada: [^1] | :tada:  |  :tada:  | :tada: [^2] | :tada: [^3] |                                                                                                                                                           |
| Enrollment Status Page               |   :tada:    | :tada:  |  :tada:  |   :tada:    | :tada:      |                                                                                                                                                           |
| Endpoint Security                    |   :tada:    | :tada:  |  :tada:  |   :tada:    | :tada:      | Security Baselines<br />Antivirus<br />Disk Encryption<br />Firewall<br />Endpoint Detection and Response<br />Attack Surface Reduction<br />Account Protection |
| Filters                              |   :tada:    | :tada:  |  :tada:  |   :tada:    |             |                                                                                                                                                           |
| Managed Google Play                  |   :tada:    |         |  :tada:  |             |             |                                                                                                                                                           |
| Notification Templates               |   :tada:    | :tada:  |  :tada:  |   :tada:    | :tada:      |                                                                                                                                                           |
| Proactive Remediation                |   :tada:    | :tada:  |  :tada:  |   :tada:    | :tada:      |                                                                                                                                                           |
| Partner Connections                  |   :tada:    |         |  :tada:  |             |             | Compliance<br />Management<br />Remote Assistance                                                                                                           |
| Shell Scripts                        |   :tada:    | :tada:  |  :tada:  |   :tada:    | :tada:      |                                                                                                                                                           |
| Custom Attributes                    |   :tada:    | :tada:  |  :tada:  |   :tada:    | :tada:      |                                                                                                                                                           |
| Powershell Scripts                   |   :tada:    | :tada:  |  :tada:  |   :tada:    | :tada:      |                                                                                                                                                           |
| Settings Catalog Policies            |   :tada:    | :tada:  |  :tada:  |   :tada:    |             |                                                                                                                                                           |
| Enrollment Configurations            |   :tada:    | :tada:  |  :tada:  |   :tada:    | :tada:      | Enrollment platform restrictions<br />Enrollment device limit<br />Windows Hello For Business                                                               |
| Windows Driver Updates            |   :tada:    | :tada:  |  :tada:  |   :tada:    |   :tada:          |
| Windows Feature Updates            |   :tada:    | :tada:  |  :tada:  |   :tada:    |   :tada:          |
| Windows Quality Updates            |   :tada:    | :tada:  |  :tada:  |   :tada:    |   :tada:          | 
| Roles            |   :tada:    | :tada:  |  :tada:  |   :tada:    |   :tada:          | Only custom roles are managed
| Scope Tags            |   :tada:    | :tada:  |  :tada:  |   :tada:    |   :tada:          |
| Activation Lock Bypass Codes            |   :tada:    |  |    |       |          |

[^1]: Only Apple Business Manager and Windows Autopilot profiles are backed up.
[^2]: Only Windows Autopilot profiles are created.
[^3]: Only Windows Autopilot profiles are removed.

## Good to know

When this tool tries to update configurations, it matches the display name. Therefore, the display name from DEV must match in PROD.

## Current known limitations

Updating Windows Update Rings configurations is currently not supported, the tool can however create update rings if they don't exist.