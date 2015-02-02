![](https://raw.githubusercontent.com/NAVADMC/SpreadModel/gh-pages/images/update1.png)

Updates are available from inside ADSM.  A button in the upper right corner shows the current status and allows the user to update whenever they want.  

1. Hovering your mouse over the "Check Updates" button will show a version code.  The code is 7 hex characters for example: "5cc5eba".  Please provide this version code whenever you report a bug or create a ticket for ADSM.
2. Selecting "Check Updates" will check the central server to see if new updates are available.  If there are new updates, the button will change to "Update ADSM".
    * If there is no update available the button text will not change.
3. Selecting "Update ADSM" will show a message that ADSM must be restarted in order to update.  You can continue work normally, but save your work.  When you close and open up the program it will update all the core files.  Your scenarios in your workspace will remain unchanged.  The one exception would be the Sample Scenario that comes with ADSM may be updated to be more realistic or useful.

![](https://raw.githubusercontent.com/NAVADMC/SpreadModel/gh-pages/images/update_prompt.png)

4. Next time you start ADSM the terminal will do a bit of extra work on bootup to apply the update.  If the update is successful you will see a new version code when you hover your mouse over "Check Updates".

### Recovery from a bad state

Always backup your Scenario files in a different location before you attempt to fix the ADSM directory.  Several layers of precautions have been installed to prevent ADSM core program files from becoming corrupted.  If somehow, you end up with a bad copy of ADSM either through update or hard drive corruption, there's still a recovery possibility.  There is a separate executable in your ADSM installation directory next to ADSM.exe called `adsm_force_reset_and_update.exe`.  Running this file will discard all local changes to ADSM core files (not your Scenarios) and will get a new version from the server.  This may take a while.  If recovery still doesn't work, delete ADSM and download a new copy from [ADSM Release](https://github.com/NAVADMC/ADSM/releases).
