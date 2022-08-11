## Graph API Permissions

The following Graph API permissions are required for IntuneCD to run.

- DeviceManagementApps.ReadWrite.All
- DeviceManagementConfiguration.ReadWrite.All
- DeviceManagementServiceConfig.ReadWrite.All
- Group.Read.All

If you just want to back up you can get away with only Read permission (except for DeviceManagementConfiguration)!

## Installation

To install IntuneCD, use pip:

`pip install IntuneCD`

Upgrade the package using pip:

`pip install IntuneCD --upgrade`