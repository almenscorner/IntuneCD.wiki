## Arguments

List of available arguments that can be passed when running `IntuneCD-startupdate`.
| Argument | Description |
|:---------|:------------|
|-p, --path|The path to which the configurations are saved|
|-m, --mode|The mode in which the script is run,<br>0 = devtoprod (backup from dev -> update to prod) uses os.environ `DEV_TENANT_NAME, DEV_CLIENT_ID, DEV_CLIENT_SECRET`<br>1 = standalone (backup from prod) uses os.environ `TENANT_NAME, CLIENT_ID,CLIENT_SECRET`|
|-a, --localauth| When this paramater is set, provide a path to a local dict file containing the following keys: `params:TENANT_NAME, CLIENT_ID, CLIENT_SECRET` when run in `standalone` mode and<br>`params:DEV_TENANT_NAME, DEV_CLIENT_ID, DEV_CLIENT_SECRET` when run in `devtoprod`|
|-c, --certauth|When using certificate auth, the following ENV variables is required:<br><ul><li>TENANT_NAME</li><li>CLIENT_ID</li><li>THUMBPRINT</li><li>KEY_FILE</li></ul>|
|-i, --interactive|When using interactive auth, the following ENV variables is required:<br><ul><li>TENANT_NAME</li><li>CLIENT_ID</li></ul>|
|-u|When this parameter is set, assignments are updated for all configurations|
|-r, --report|When this parameter is set, no updates are pushed to Intune but the change summary is pushed to the frontend|
|-e, --exclude|List of objects to exclude from the update, separated by space. Available options are: <ul><li>assignments</li><li>AppConfigurations</li><li>AppProtection</li><li>Compliance</li><li>NotificationTemplate</li><li>Profiles</li><li>AppleEnrollmentProfile</li><li>WindowsEnrollmentProfile</li><li>EnrollmentStatusPage</li><li>Filters</li><li>Intents</li><li>ProactiveRemediation</li><li>PowershellScripts</li><li>ShellScripts</li><li>ConfigurationPolicies</li><li>ConditionalAccess</li></ul>|
|-f, --frontend|Set the frontend URL to update with configuration changes and update stream. Requires os.environ `API_KEY`|

## Run Update locally

In the example below, since it is run from the terminal interactively, the `-i` argument is used for interactive authentication. The tool will get the configurations from Intune and compare them to the configurations locally. If any differences are found, they will be pushed to Intune automatically since `-r` is not specified.

```shell
IntuneCD-startupdate -i -p /tmp/IntuneBackup
```