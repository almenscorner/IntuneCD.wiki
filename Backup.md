## Arguments

List of available arguments that can be passed when running `IntuneCD-startbackup`.
| Argument | Description |
|:---------|:------------|
|-o, --output|The format backups will be saved as, valid options are `json` or `yaml`. Default is json|
|-p, --path|The path to which the configurations will be saved|
|-m, --mode|The mode in which the script is run,<br>0 = devtoprod (backup from dev -> update to prod) uses os.environ `DEV_TENANT_NAME, DEV_CLIENT_ID, DEV_CLIENT_SECRET`<br>1 = standalone (backup from prod) uses os.environ `TENANT_NAME, CLIENT_ID,CLIENT_SECRET`|
|-a, --localauth| When this parameter is set, provide a path to a local dict file containing the following keys: `params:TENANT_NAME, CLIENT_ID, CLIENT_SECRET` when run in `standalone` mode and<br>`params:DEV_TENANT_NAME, DEV_CLIENT_ID, DEV_CLIENT_SECRET` when run in `devtoprod`|
|-c, --certauth|When using certificate auth, the following ENV variables is required:<br><ul><li>TENANT_NAME</li><li>CLIENT_ID</li><li>THUMBPRINT</li><li>KEY_FILE</li></ul>|
|-i, --interactiveauth|When using interactive auth, the following ENV variables is required:<br><ul><li>TENANT_NAME</li><li>CLIENT_ID</li></ul>|
|-e, --exclude|List of objects to exclude from the backup, separated by space. Available options are: <ul><li>assignments</li><li>AppConfigurations</li><li>AppProtection</li><li>APNs</li><li>VPP</li><li>Applications</li><li>Compliance</li><li>NotificationTemplate</li><li>Profiles</li><li>GPOConfigurations</li><li>AppleEnrollmentProfile</li><li>WindowsEnrollmentProfile</li><li>EnrollmentStatusPage</li><li>Filters</li><li>ManagedGooglePlay</li><li>Intents</li><li>CompliancePartner</li><li>ManagementPartner</li><li>RemoteAssistancePartner</li><li>ProactiveRemediation</li><li>PowershellScripts</li><li>ShellScripts</li><li>ConfigurationPolicies</li><li>ConditionalAccess</li><li>EnrollmentConfigurations</li><li>DeviceManagementSettings</li><li>CustomAttributes</li><li>DeviceCategories</li><li>windowsDriverUpdates</li><li>windowsFeatureUpdates</li><li>windowsQualityUpdates</li><li>entraApplications</li><li>entraAuthenticationFlowsPolicy</li><li>entraAuthenticationMethods</li><li>entraAuthorizationPolicy</li><li>entraB2BPolicy,entraDeviceRegistrationPolicy</li><li>entraExternalIdentitiesPolicy</li><li>entraGroupSettings</li><li>entraRoamingSettings</li><li>entraSecurityDefaults</li><li>entraSSPR</li><li>entraUserSettings</li><li>entraDomains</li><li>Roles</li><li>ScopeTags</li><li>VPPusedLicenseCount</li><li>CompliancePartnerHeartbeat</li><li>DeviceCompliancePolicies</li><li>ComplianceScripts</li><li>ReusablePolicySettings</li><li>GPlaySyncTime</li></ul>|
|-f, --frontend|**DEPRECATED**|
|--intunecdmonitor|When this parameter is set, the script is run in the IntuneCDMonitor context|
|--prefix|When set, only backs up configurations whose name starts with the configured prefix|
|-ap, --autopilot|If set to True, a record of autopilot devices will be saved|
|--append-id|When set, the id of the configuration will be appended to the name of the exported file|
|--entrabackup|When set, backs up Entra configurations|
|--ignore-omasettings|When set, ignores encrypted OMA Settings configuration type. Useful if you only want read permissions to Graph API.|
|--activationlock|When set, backs up Activation Lock Bypass Codes|
|--scopes|The scopes to use when obtaining an access token interactively separated by space. Only used when using interactive auth. Default is:<br> <ul><li>DeviceManagementApps.ReadWrite.All</li><li>DeviceManagementConfiguration.ReadWrite.All</li><li>DeviceManagementManagedDevices.Read.All</li><li>DeviceManagementServiceConfig.ReadWrite.All</li><li>DeviceManagementRBAC.ReadWrite.All</li><li>Group.Read.All</li><li>Policy.ReadWrite.ConditionalAccess</li><li>Policy.Read.All</li></ul>|
|-v, --verbose|Prints verbose output|
|--audit|When set, the script will process the audit data from Intune and commit the changes to the git repo using the name of the user who made the change and the date and time of the change.<br> To configure the amount of days back to get from the audit logs, set the env var `AUDIT_DAYS_BACK` to a number of days.|
|--token|The authentication token to use for the backup if not using an app registration|
|--exit-on-error|When this parameter is set, IntuneCD will exit on error|
|--max-workers|The maximum number of workers to use when running the backup. If hitting rate limits, reduce this number. If not hitting rate limits, increase this number for faster backups.|
|--platforms|Configures the platform type to backup configurations for. Default is all, valid options are 'mobile', 'mac' and 'windows' separated by space.|
|--skip-archive|When set, the script will not move files to archive. Might require manual cleanup.|
|--enrich-documentation | If set, fetches and stores Intune configurationSettings and configurationCategories for SettingsCatalog documentation enrichment. Requires the documentation process to be run with --enrich-documentation as well.|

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
    - Conditional Access'
    - Custom Attributes
    - Device Categories
    - Device Configurations
        - mobileconfig
    - Enrollment Configurations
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

Or, using the new style:

```shell
IntuneCD backup -i -p /tmp/IntuneBackup -o yaml
```

## Run Backup in a pipeline

In the example pipeline below, the backup is running with the parameters `-m 1` (standalone mode) and `-o yaml` (output configurations in yaml format). If you are running this in DEV -> PROD mode, remove -m and add DEV_ in front of all env: variables except for REPO_DIR. CLIENT_SECRET should be added as a secret variable.

### DEV env variables

```yaml
  env:
    REPO_DIR: $(REPO_DIR)
    DEV_TENANT_NAME: $(TENANT_NAME)
    DEV_CLIENT_ID: $(CLIENT_ID)
    DEV_CLIENT_SECRET: $(CLIENT_SECRET)
```

```yaml
pool:
  vmImage: ubuntu-latest

variables:
  REPO_DIR: $(Build.SourcesDirectory)
  TENANT_NAME: example.onmicrosoft.com
  CLIENT_ID: xxxxxxxx-xxxxx-xxxx-xxxx-xxxxxxxxxxxx

steps:

- checkout: self
  persistCredentials: true

- script: pip3 install IntuneCD
  displayName: Install IntuneCD

- script: |
      git config --global user.name "devopspipeline"
      git config --global user.email "devopspipeline@azuredevops.local"
  displayName: Configure Git

- script: IntuneCD-startbackup -m 1 -o yaml
  env:
    REPO_DIR: $(REPO_DIR)
    TENANT_NAME: $(TENANT_NAME)
    CLIENT_ID: $(CLIENT_ID)
    CLIENT_SECRET: $(CLIENT_SECRET)
  displayName: Run IntuneCD backup

- script: |
    export branch_name=configs-`date +'%Y-%m-%d-%H-%M'`
    cd $(REPO_DIR)
    git checkout -b $branch_name
    git add --all
    git commit -m "Updated configurations"
    git push --set-upstream origin $branch_name
  displayName: Commit changes
```