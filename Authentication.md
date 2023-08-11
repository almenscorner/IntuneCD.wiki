## Client Credentials

When using client credentials to authenticate, the environment variables for `TENANT_NAME`, `CLIENT_ID` and client `CLIENT_SECRET` be set or a JSON must be provided.

If the mode is set to 0 (default), add the tenant to the environment variable as well, for example `DEV_CLIENT_ID`.

When using `--localauth`, the JSON provided must have the following format,
```json
{
    "params":{
        "TENANT_NAME": "",
        "CLIENT_ID": "",
        "CLIENT_SECRET": ""
    }
}
```

## Certificate

You can choose to authenticate with a certificate uploaded to your Azure AD App Registration by adding the `-c` parameter. In addition you must set ENV variables for `KEY_FILE` and specify the path to the private key of the certificate, and, `THUMBPRINT` and specify the thumbprint of the certificate added to the app registration. If using this option, do not specify the `-m` parameter.

Additional information can be found [here](https://learn.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app#add-credentials).

## Interactive

If you are running the tool interactively and want to authenticate with your own account, add the `-i` parameter. When the tool is run a browser window will open asking you to authenticate. If using this option, do not specify the `-m` parameter. If using interactive mode, a Mobile and desktop applications Redirect URI need to be added to the app registration with the value `http://localhost`.