# Using Automatic Deployment with Azure and GitHub

## Steps

📓 Note: You should not setup automatic deployment on production app services, however it should be totally okay to do this on say a _staging deployment slot_. See also [Set up staging environments for web apps in Azure App Service](https://docs.microsoft.com/en-us/azure/app-service/web-sites-staged-publishing)!

1. Open Azure portal (https://portal.azure.com)
2. Open the Web App Service which will host the application
3. Under Deployment click **Deployment options**
4. Now click **Choose Source** and select **GitHub**
5. Now click **Authorization** and click the **Authorize** button
6. A pop-up will appear for you to log into GitHub. **Log in and authorize Azure Management Portal** access to your GitHub repository.
7. Now back in Azure click **OK**
8. Select the organization
9. Then select the project
10. Finally select the branch
11. With deployment option information filled out, click OK
12. Now go back to Deployment options, you should see progress of the build
13. If the deployment fails you can click on the item to see information (like full deployment logs)
14. After successful deployment go test the site if you're using deployment slots:
    1. Test the staging website
    2. If everything looks good then [swap the slot](https://docs.microsoft.com/en-us/azure/app-service/web-sites-staged-publishing#swap-deployment-slots)
    3. And finally update the [`stable` branch with latest version of `master`](https://github.com/EduShareOntario/Academic-and-Career-Prep/wiki/Branching-Strategy#stable-branch).

## Deploy node.js from specific folder
> Let's say that you have one repo that contains two different ASP.NET projects (possibly in the same solution), which you want to deploy to different sites. You couldn't use a .deployment file here, as it can only point to one project.
>
> Instead, you can use App Settings to set the same values that are supported in the .deployment file. The steps are:
>
> * Go to the Configure tab for you site in the Azure portal
> * Add an App Setting called `PROJECT`, and set its value to something like `WebProject/WebProject.csproj`
> * Then in your other web site you can set `PROJECT` to point to a different `.csproj` file.
>
> _- [Customizing deployments](https://github.com/projectkudu/kudu/wiki/Customizing-deployments)_

> ## Deploying a specific ASP.NET or ASP.NET Core project file
>
> You can specify the path to the project file, relative to the root of your repo. Note that this is not a path to the solution file (.sln), but to the project file (.csproj/.vbproj). The reason for this is that Kudu only builds the minimal dependency tree for this project, and avoids building unrelated projects in the solution that are not needed by the web project.
>
> Here is an example:
> ```
> [config]
> project = WebProject/WebProject.csproj
> ```
> ## Deploying a specific folder for a Node, PHP, or ASP.NET site
>
> If the folder you want to deploy is not the root of the repository, you can specify which folder to deploy. e.g.
> ```
> [config]
> project = MyWebRoot
> ```
> In case you have a solution/project file in your repository but you want it to be ignored and have your full repo deployed as a web site, you can use the following (e.g. Orchard use this):
> ```
> [config]
> project = .
> ```
>
> _- [Customizing deployments](https://github.com/projectkudu/kudu/wiki/Customizing-deployments)_

## Do gulp build after deployment

Just make sure you have `gulp build` in the `postinstall` of `package.json`

Something like this:
```
{
    // ...
    "scripts": {
        // ...
        "postinstall": "gulp installTypings && bower install && gulp build",
        // ...
    }
    // ...
}
```

## References
* https://blog.github.com/2015-09-15-automating-code-deployment-with-github-and-azure/
* https://github.com/projectkudu/kudu/wiki/Custom-Deployment-Script
* https://github.com/projectkudu/kudu/wiki/Customizing-deployments

# Using ZipDeploy

## Prerequisites
* Git (also setup in PATH)
* node.js

## Steps
1. Clone the `master` branch to local computer
2. Open PowerShell
3. `cd <local clone location>`
3. Run command to put the application into a .zip folder
```PowerShell
Compress-Archive -Path * -DestinationPath AcademicApp.zip
```
4. Open a browser and navigate to `https://<app_name>.scm.azurewebsites.net/ZipDeploy`
5. Drag-and-drop the .zip file onto the page
   > When deployment is in progress, an icon in the top right corner shows you the progress in percentage. The page also shows verbose messages for the operation below the explorer area. When it is finished, the last deployment message should say `Deployment successful`.
6. After a successful deployment update the [`stable` branch with latest version of `master`](https://github.com/EduShareOntario/Academic-and-Career-Prep/wiki/Branching-Strategy#stable-branch).

## References
https://docs.microsoft.com/en-us/azure/app-service/app-service-web-get-started-nodejs

# Troubleshooting
To view console.log go to `https://<application name>.scm.azurewebsites.net/api/logstream`