Once you install and launch the Chronos app, you will need to select your preferred working directory to save app projects. If you don't set a preferred working directory, Chronos will simply create a new folder on your c:\ named 'Chronos' and use this to store app folders. This will be useful for documentation when troubleshooting package install errors or updating packages.

1.) To set the working directory, click 'App Library' on the main menu. Now click 'Change Library'. Select the folder path you wish to use for storing app files and scripts. Chronos will create a new folder in the folder selected (named 'Chronos') and use it to build file trees for compressing into Win32 format.

2.) To create your first IntuneWin app, navigate to the main menu of Chronos and select 'New App'. Enter the package name, publisher and version.

3.) If the installer you are creating has any conflicting processes, specify them by their task manager process name in single quotes in the 'enter conflicts' text field. If you have multiple conflicting processes, seperate them by commas. Example: 'OUTLOOK.exe','MSPUB.exe'

(conflicting processes will be prompted to the user to be closed before the installation will continue)

4.) add any support files such as .MST transform or .LIC license files that need to be referenced during the install. don't select the main installer here

5.) select the primary installer file. Can be .msi or .exe

6.) if a restart is necessary, check the box.

7.) Ensure all fields are accurate then create app. an IntuneWin file will be created in the 'out' folder of the project folder in your working directory. example using default working directory: c:\Chronos\*App Name*\Out. You also have the option to download the intunewin file once compressed but the IntuneWin file will be found in the Out folder of your app name working directory regardless.

8.) Open your browser and navigate to Intune Admin Center and sign in. (Application manager permissions are required) 

9.) On the home page of Intune, go to Apps > Windows > Add > Win32 app type > now select your intunewin file from your out folder. enter all required fields and click next.

10.) on the program tab, enter the following command as the install command: powershell.exe -Executionpolicy Bypass -File .\Setup.ps1

11.) Depending on the software you are deploying, you will need to do your own research on the uninstall command since it varies. If you're deploying a file management package

11.)