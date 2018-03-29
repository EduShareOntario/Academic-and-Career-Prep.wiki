# Prerequisites
* Git (also setup in PATH)
* node.js

# Steps
1. Clone the `stable` branch to local computer
2. Open PowerShell
3. `cd <local clone location>`
3. Run command to put the application into a .zip folder
```PowerShell
Compress-Archive -Path * -DestinationPath AcademicApp.zip
```
4. Open a browser and navigate to `https://<app_name>.scm.azurewebsites.net/ZipDeploy`
5. Drag-and-drop the .zip file onto the page
   > When deployment is in progress, an icon in the top right corner shows you the progress in percentage. The page also shows verbose messages for the operation below the explorer area. When it is finished, the last deployment message should say `Deployment successful`.

# References
https://docs.microsoft.com/en-us/azure/app-service/app-service-web-get-started-nodejs