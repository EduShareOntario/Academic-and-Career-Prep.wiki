# Using Automatic Deployment with Azure and GitHub

## Steps
1. Open Azure portal (https://portal.azure.com)
2. Open the Web App Service which will host the application
3. Under Deployment click **Deployment options**
4. Now click **Choose Source** and select **GitHub**
5. Now click **Authorization ** and click the **Authorize** button
6. A pop-up will appear for you to log into GitHub. **Log in and authorize Azure Management Portal** access to your GitHub repository.
7. Now back in Azure click **OK**
8. Select the organization
9. Then select the project
10. Finally select the branch
11. With deployment option information filled out, click OK
12. Now go back to Deployment options, you should see progress of the build
13. If the deployment fails you can click on the item to see information (like full deployment logs)

## Modify deploy.cmd for node.js deployments

Better yet! Just make sure you have `gulp build` in the `postinstall` of `package.json`

For example:
https://github.com/EduShareOntario/Academic-and-Career-Prep/blob/46e1d377e086fbbe53686391ee5b09cd03228ad7/package.json#L11

~~To get node.js deploying and building I had to modify `deploy.cmd`.~~
1. ~~Open `https://<your application>.scm.azurewebsites.net`~~
2. ~~Go to Debug console > PowerShell~~
3. ~~Now navigate to `D:\home\site\deployments\tools` folder and open `deploy.cmd` for editing~~
4. ~~Locate this section of code:~~
```
:: 3. Install npm packages
IF EXIST "%DEPLOYMENT_TARGET%\package.json" (
  pushd "%DEPLOYMENT_TARGET%"
:: ... <snip> ...
)
```
5. ~~After that section add the following:~~
```
:: 4. Build solution
IF EXIST "%DEPLOYMENT_TARGET%\gulpfile.ts" (
 pushd "%DEPLOYMENT_TARGET%"
 call :ExecuteCmd !NPM_CMD! run build
 IF !ERRORLEVEL! NEQ 0 goto error
 popd
)
```
6. ~~Save `deploy.cmd`~~

## References
https://blog.github.com/2015-09-15-automating-code-deployment-with-github-and-azure/

# Using ZipDeploy

## Prerequisites
* Git (also setup in PATH)
* node.js

## Steps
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

## References
https://docs.microsoft.com/en-us/azure/app-service/app-service-web-get-started-nodejs

# Troubleshooting
To view console.log go to `https://<application name>.scm.azurewebsites.net/api/logstream`