# Do not check sensitive data into the repository

If our goal is to share our code with other institutions we have to ensure that any sensitive information is not in our code repository. 


## Configuration files
i.e. (web.config, app.config, settings.json etc.)

1. Create a copy of the config file  in your local repository - call it (YourName)<name>.config
1. Add your file (YourName)<name>.config to .gitignore - **you never want to check this file in**.
1. Paste the correct values into this file - the sensitive values are stored in our _KeePass for Pleasant password server_. If you require the values for an application, contact one of the Georgian admins and they will get a copy of the values for you. 
1. When testing - copy the contents of (YourName)<name>.config to <name>.config.
1. Be sure to **undo the changes of the config file** when committing. 
1. When we deploy, the contents of Web.Release.config are replaced with the values from the _KeePass for Pleasant password server_  - entry: **Portal\GeorgianServicesAddInWeb Web.config**

## Appmanifest.xml
The appmanifest will have the client id and we don't want this in the repository.

Do the following
1. Set the ClientId to *. The client id is for production purposes only, for debugging locally we can set the client id to *
 
<AppPrincipal>
    <!--For debugging locally set the ClientId to *-->
    <RemoteWebApplication ClientId="*" />
  </AppPrincipal>

1. When we deploy to production, the ClientId will be replaced with the ClientId value stored in our _KeePass for Pleasant password server_  - entry: **Portal\GeorgianServicesAddin AppManifest** 

## How To Remove Sensitive Data

If you committed sensitive data, such as a password, SSH key or ClientId into a Git repository, you can remove it from the history. To entirely remove unwanted files from a repository's history you can use the git filter-branch command.

git filter-branch --force --index-filter \
'git rm --cached --ignore-unmatch PATH-TO-YOUR-FILE-WITH-SENSITIVE-DATA' \
--prune-empty --tag-name-filter cat -- --all

Push your local repo to GitHub

git push origin --force --all

In order to remove the sensitive file from your tagged releases, you'll also need to force-push against your Git tags:

git push origin --force --tags
