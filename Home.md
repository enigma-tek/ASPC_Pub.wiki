ASPC (or **Azure Service Principal Checker**) is a set of tools used to check your Azure App Registrations (Service Principals) to check if the Password Credential or Key Credentials (referred to generally as "Certificates" or "Keys" from here out) are expiring and to let you know.

### After reading the Welcome page, we suggest you review the "Before you begin page", well.. Before you begin!!   [Before You Begin](https://github.com/enigma-tek/ASPC_Pub/wiki/ASPC---Before-you-begin)

### What it does:
* Will email a report every day (or on your defined schedule) to an address (IT department, DevOps, etc) with any Certificates or Keys expiring within the time frame that you set to check for (default 30 days). Also shows (or you can disable) already expired Certs/Keys.
* Email anyone else who may need to know (if the key was shared).
* Add notes for internal staff or external parties. What the Cert/Key is for, where it needs to go, etc.

### There are three "Pieces" of software that are in the tool set:
1. The installer/uninstaller - Will add the appropriate directories, download the main "engine", config tool and updater, create shortcuts and base config files
2. The Config Tool - Used to configure the Alert Definitions, Setup or change the Scheduled Task to run the Engine, Setup secure credentials for the engine to use and change the settings the Engine uses
3. The ASPC engine - Looks at your App Registrations, grabs information on the Certs/Keys expiring (NOT THE KEYS THEMSELVES!) and compares that information with your Alert Definitions. It then generates a report based on the information gathered and sends out email(s)

Any questions, comments or requests - Please email them to enigma-tek@outlook.com

The report email looks like this (minus the obfuscation :) )
![image](https://github.com/enigma-tek/ASPC_Pub/assets/127350436/240eafbb-7638-4f21-90c4-dbfe073ce656)
