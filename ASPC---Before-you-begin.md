## Before you begin we will go over the pre-requisites and the basic order of installation and setup.

**_Lets get a few things out of the way first._** First off, all of the utilities here are written in PowerShell. The Gui parts were created in Poshgui.com and then turned into Executables. The reason for the Executables is to make them more portable, and well lets be honest, so people dont steal our work. Second: Security - We have taken every measure we can to protect you from threats, **BUT** this is your environment. **YOU** are ultimately responsible for the Windows machine that this will run in. By using these utilities in **ANY** manner, you agree to the EULA listed on this site. We make note in each configuration page the way you **SHOULD** do something and the way you **COULD** do it. Its your choice how far you take the security of your environment.

## Pre-requisites
1. You will need a certificate (this is used for the SP that connects to Azure)
> The certificate does not need to be from a Cert Authority (Eg. GoDaddy). It can be a self signed certificate BUT you will need -
> both the .cer version AND the .pfx version with its password
2. You will need to be able to create or have created a service principal in Azure (Azure AD / App Registrations)
> The ability to give that service principal the correct permissions
3. Create a local account on the computer you are running this on (you can use a domain account if needed, but make sure the password is not going to expire quickly)
> It will need to be in the Administrator Group
4. You will need to be an Administrator on the machine that you are installing the software on and running the Config utility

## Install Steps
1. Run the installer on the computer you are running ASPC on. (AS administrator)
> This will setup the folder/files/shortcuts and download the other utilities
2. Once complete, open the Configurator tool using one of the shortcuts on your desktop
3. With the configurator open
> First - The credentials page. Fill in the Service principal section and upload your PFX. Go to the Email Account page and fill that out. 
> Second - Open the tasks page and fill it out and save it.
> Third - Go to the Engine Config page and change out the settings that need to be changed. If you completed the steps in this order you should be able to run "Engine Test"
4. At this point you are ready to go and you can have the default report sent to.
5. Now that you have the report emailing you, start adding in Alert Definitions to further along your documentation and alerting

Now that you have read the before you begin overview, please note that the whole process to get up and running (if you have all the right priveleges and a certificate) will take about an hour from start to finish. You can head to the [Start Here](https://github.com/enigma-tek/ASPC_Pub/wiki/Start-Here-%E2%80%90-Pre%E2%80%90Requisites) page whenever your ready. Let us know if you run into any issues. Our email address is on the about page.