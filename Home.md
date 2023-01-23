## Introduction

IntuneCD or, Intune Continuous Delivery as it stands for is a Python package that is used to backup, update and document configurations in Intune. It was created with running it from a CI/CD pipeline in mind. Using this approach we get complete history of which configurations have been changed and what setting has been changed.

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