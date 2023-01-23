## Getting Started

### Azure AD App Registration permissions

Before using this tool, create an app registation in Azure AD with the following application permissions granted.

- DeviceManagementApps.ReadWrite.All
- DeviceManagementConfiguration.ReadWrite.All
- DeviceManagementServiceConfig.ReadWrite.All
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

### Basic pipelines

Below, you can find basic examples of how a pipeline can look like in Azure DevOps for backing up a Intune DEV environment and updating a PROD Environment:

#### Backup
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

#### Update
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