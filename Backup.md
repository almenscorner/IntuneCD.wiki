## Arguments

List of available arguments that can be passed when running `IntuneCD-startbackup`.
| Argument | Description |
|:---------|:------------|
|-o, --output|The format backups will be saved as, valid options are `json` or `yaml`. Default is json|
|-p, --path|The path to which the configurations will be saved|
|-m, --mode|The mode in which the script is run,<br>0 = devtoprod (backup from dev -> update to prod) uses os.environ `DEV_TENANT_NAME, DEV_CLIENT_ID, DEV_CLIENT_SECRET`<br>1 = standalone (backup from prod) uses os.environ `TENANT_NAME, CLIENT_ID,CLIENT_SECRET`|
|-a, --localauth| When this paramater is set, provide a path to a local dict file containing the following keys: `params:TENANT_NAME, CLIENT_ID, CLIENT_SECRET` when run in `standalone` mode and<br>`params:DEV_TENANT_NAME, DEV_CLIENT_ID, DEV_CLIENT_SECRET` when run in `devtoprod`|
|-c, --certauth|When using certificate auth, the following ENV variables is required:<br><ul><li>TENANT_NAME</li><li>CLIENT_ID</li><li>THUMBPRINT</li><li>KEY_FILE</li></ul>|
|-i, --interactive|When using interactive auth, the following ENV variables is required:<br><ul><li>TENANT_NAME</li><li>CLIENT_ID</li></ul>|
|-e, --exclude|List of objects to exclude from the backup, separated by space. Available options are: <ul><li>assignments</li><li>AppConfigurations</li><li>AppProtection</li><li>APNs</li><li>VPP</li><li>Applications</li><li>Compliance</li><li>NotificationTemplate</li><li>Profiles</li><li>GPOConfigurations</li><li>AppleEnrollmentProfile</li><li>WindowsEnrollmentProfile</li><li>EnrollmentStatusPage</li><li>Filters</li><li>ManagedGooglePlay</li><li>Intents</li><li>CompliancePartner</li><li>ManagementPartner</li><li>RemoteAssistancePartner</li><li>ProactiveRemediation</li><li>PowershellScripts</li><li>ShellScripts</li><li>ConfigurationPolicies</li><li>ConditionalAccess</li></ul>|
|-f, --frontend|Set the frontend URL to update with configuration count and backup stream. Requires os.environ `API_KEY`|
|-ap, --autopilot|If set to True, a record of autopilot devices will be saved|

## Folder structure

When a backup is performed, the configurations will be saved using the following folder structure in the path specified in `-p`:
```
- Root
    - App Configuration
    - App Protection
    - Apple Push Notification
    - Apple VPP Tokens
    - Applications
        - Android
        - iOS
        - macOS
        - Windows
    - Compliance Policies
        - Message Templates
        - Policies
    - Conditional Access
    - Device Configurations
        - mobileconfig
    - Enrollment Profiles
        - Apple
        - Windows
    - Filters
    - Group Policy Configurations
    - Managed Google Play
    - Management Intents
        - Intent Type
    - Proactive Remediations
        - Script Data
    - Scripts
        - Powershell
            - Script Data
        Shell
            - Script Data
    - Settings Catalog
```

## Run Backup locally

In the example below, since it is run from the terminal interactively, the `-i` argument is used for interactive authentication. Additionally, the backup's output will be in YAML format instead of JSON as specified in `-o`.

```shell
IntuneCD-startbackup -i -p /tmp/IntuneBackup -o yaml
```