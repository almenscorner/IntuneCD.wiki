## Getting Started

### Azure AD App Registration permissions

Before using this tool, create an app registration in Azure AD with the following application permissions granted.

- DeviceManagementApps.ReadWrite.All
- DeviceManagementConfiguration.ReadWrite.All
- DeviceManagementServiceConfig.ReadWrite.All
- DeviceManagementManagedDevices.ReadWrite.All
- Group.Read.All
- Policy.Read.All
- Policy.ReadWrite.ConditionalAccess

### Installing

IntuneCD is built using Python and requires Python version 3.8 or higher to be installed. To install Python on your device, head over to https://python.org

The tool can run on any platform, and does not require you to have any knowledge of Python.

IntuneCD is available on PyPi and can be installed using pip:
```shell
pip install IntuneCD
```

### Updating

Updating IntuneCD is also done using pip:
```shell
pip install IntuneCD --upgrade
```

### Help

To see what parameters you must provide when using IntuneCD, run the following in your terminal:

```shell
IntuneCD-startbackup --help
```
```shell
IntuneCD-startupdate --help
```
```shell
IntuneCD-startdocumentation --help
```