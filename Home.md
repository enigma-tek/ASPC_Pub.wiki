ASPC (or **Azure Service Principal Checker**) is a set of tools used to check your Azure App Registrations (Service Principals) to check if the PAssword Credential or Key Credentials (referred to generally as "Keys" from here out) are expiring and to let you know.

### After reading the Welcome page, we suggest you review the Before you begin page, well.., Before you begin!! [Before You Begin](https://github.com/enigma-tek/ASPC_Pub/wiki/ASPC---Before-you-begin)

### What it does:
* Will email a report every day to an address (IT department, DevOps, etc) with - any keys expiring within the time frame that you set to check for (default 30 days)
* Email anyone else who may need to know (if the key was shared). This is done with the Alert Definitions
* List any keys that are expiring if there is no corresponding Alert Definition
* Ability to run on-demand reports

### There are four "Pieces" of software that are in the tool set:
1. The installer/uninstaller - Will add the appropriate directories (under "Program Files") download the main "engine", config tool and updater, create shortcuts and base config files
2. The Config Tool - Used to configure the Alert Definitions, Setup or change the Scheduled Task to run the Engine, Setup secure credentials for the engine to use and allow you to run a set of reports
3. The ASPC engine - Looks at your App Registrations, grabs information on the keys expiring (not the keys!) and compares that information with your Alert Definitions. It then generates a report based on the information gathered and sends out email(s)
4. Reports - Allows you to run on-demand reports from the Configurator