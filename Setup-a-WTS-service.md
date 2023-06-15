# General
To setup a WTS service (after installation ofcourse) you need to configure a correct `appsettings.json` file, in this Wiki we will describe all the properties of the `appsettings.json` file. 

# 'Wts' object
In the appsettings.json of the WTS, the Wiser Task Scheduler itself can be set under the key "Wts". This object contains the following properties;
| Property name | Mandatory | Default value | Explaination |
| ------ | ------ | ------ | ------ |
| Name | no | Wiser Task Scheduler (_Machine name_) | The name of the WTS that can be used to identify the correct WTS in log files, for example.<br><br>If no name is specified, the default is used where the name of the machine on which the WTS is running is included. |
| SecretsBaseDirectory | yes | Null | The absolute path to the folder containing the "wts-appsettings-secrets.json". This file contains all the secret keys. See section "Secrets" for more information. |
| MainService | yes | Null | Determines how often new configurations must be read and where to find the configuration of the runschemes with its actions. See section "MainService" for more information. |
| CleanupService | no | Default values of 'Cleanupservice' | How the cleanup of log files should be handled. See section "CleanupService" for more information. |

Example:
```
"Wts": {
    "Name": "Customer name",
    "SecretsBaseDirectory": "C:\\WiserSecrets\\",
    "MainService": {
        "LocalConfiguration": "C:\WTS configurations\WTSTestSettings.xml",
        "LocalOAuthConfiguration": "C:\WTS configurations\OAuthSettings.xml",
        "RunScheme": {
            "Type": "Continuous",
            "TimeId": 0,
            "Delay": "00:05:00"
            }
        },
    "CleanupService": {
        "LogFileFolderPaths": [ "C:/temp/wiser_task_scheduler/" ]
    }
}
```

## MainService object
