## Arguments

List of available arguments that can be passed when running `IntuneCD-startupdate`.
| Argument | Description |
|:---------|:------------|
|-p, --path|The path to which the configurations are saved|
|-m, --mode|The mode in which the script is run,<br>0 = devtoprod (backup from dev -> update to prod) uses os.environ `DEV_TENANT_NAME, DEV_CLIENT_ID, DEV_CLIENT_SECRET`<br>1 = standalone (backup from prod) uses os.environ `TENANT_NAME, CLIENT_ID,CLIENT_SECRET`|
|-a, --localauth| When this paramater is set, provide a path to a local dict file containing the following keys: `params:TENANT_NAME, CLIENT_ID, CLIENT_SECRET` when run in `standalone` mode and<br>`params:DEV_TENANT_NAME, DEV_CLIENT_ID, DEV_CLIENT_SECRET` when run in `devtoprod`|
|-c, --certauth|When using certificate auth, the following ENV variables is required:<br><ul><li>TENANT_NAME</li><li>CLIENT_ID</li><li>THUMBPRINT</li><li>KEY_FILE</li></ul>|
|-i, --interactiveauth |When using interactive auth, the following ENV variables is required:<br><ul><li>TENANT_NAME</li><li>CLIENT_ID</li></ul>|
|-u, --update-assignments|When this parameter is set, assignments are updated for all configurations|
|-r, --report|When this parameter is set, no updates are pushed to Intune but the change summary is pushed to the frontend|
|-e, --exclude|List of objects to exclude from the update, separated by space. Available options are: <ul><li>AppConfigurations</li><li>AppProtection</li><li>Compliance</li><li>NotificationTemplate</li><li>Profiles</li>GPOConfigurations</li><li>AppleEnrollmentProfile</li><li>WindowsEnrollmentProfile</li><li>EnrollmentStatusPage</li><li>Filters</li><li>Intents</li><li>ProactiveRemediation</li><li>PowershellScripts</li><li>ShellScripts</li><li>ConfigurationPolicies</li><li>ConditionalAccess</li>EnrollmentConfigurations</li><li>DeviceManagementSettings</li><li>CustomAttributes</li><li>DeviceCategories</li><li>Roles</li><li>ScopeTags</li><li>DeviceCompliancePolicies</li><li>ComplianceScripts</li><li>ReusablePolicySettings</li><li>entraAuthenticationFlowsPolicy</li><li>entraAuthenticationMethods</li><li>entraAuthorizationPolicy</li><li>entraB2BPolicy</li><li>entraDeviceRegistrationPolicy</li><li>entraExternalIdentitiesPolicy</li><li>entraGroupSettings</li><li>entraRoamingSettings</li><li>entraSecurityDefaults</li><li>entraSSPR</li><li>entraAuthenticationMethodsConfigurations</li><li>entraDomains</li></ul>|
|-g, --create-groups|When this parameter is set, groups are created if they do not exist|
|--intunecdmonitor|When this parameter is set, the script is run in the IntuneCDMonitor context|
|--remove|When this parameter is set, configurations in Intune that are not in the backup are removed|
|--entraupdate|When this parameter is set, the script will also update Entra configurations|
|--scopes|The scopes to use when obtaining an access token interactively separated by space. Only used when using interactive auth. Default is:<br> <ul><li>DeviceManagementApps.ReadWrite.All</li><li>DeviceManagementConfiguration.ReadWrite.All</li><li>DeviceManagementManagedDevices.Read.All</li><li>DeviceManagementServiceConfig.ReadWrite.All</li><li>DeviceManagementRBAC.ReadWrite.All</li><li>Group.Read.All</li><li>Policy.ReadWrite.ConditionalAccess</li><li>Policy.Read.All</li></ul>|
|-v, --verbose|Prints verbose output|
|-t, --token|The authentication token to use for the update if not using an app registration|
|--exit-on-error|When this parameter is set, IntuneCD will exit on error|
|--max-workers|Maximum number of concurrent threads when updating, default is 10|

## Run Update locally

In the example below, since it is run from the terminal interactively, the `-i` argument is used for interactive authentication. The tool will get the configurations from Intune and compare them to the configurations locally. If any differences are found, they will be pushed to Intune automatically since `-r` is not specified.

```shell
IntuneCD-startupdate -i -p /tmp/IntuneBackup
```

Or, using the new style:

```shell
IntuneCD update -i -p /tmp/IntuneBackup
```

## Run Update in a pipeline

In the example pipeline below, the update is running with the parameter `-m 1` (standalone mode). If you are running this in DEV -> PROD mode, remove -m and add PROD_ in front of all env: variables except for REPO_DIR. CLIENT_SECRET should be added as a secret variable.

### PROD env variables

```yaml
  env:
    REPO_DIR: $(REPO_DIR)
    PROD_TENANT_NAME: $(TENANT_NAME)
    PROD_CLIENT_ID: $(CLIENT_ID)
    PROD_CLIENT_SECRET: $(CLIENT_SECRET)
```

```yaml
trigger:
- main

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

- script: IntuneCD-startupdate -m 1
  env:
    REPO_DIR: $(REPO_DIR)
    TENANT_NAME: $(TENANT_NAME)
    CLIENT_ID: $(CLIENT_ID)
    CLIENT_SECRET: $(CLIENT_SECRET)
  displayName: Run update
```