## Prerequisites

To begin, you will need:

1. An Azure subscription where you can create the following kinds of resources:

	- App service

	- App service plan

	- Azure storage account

	- Bot channels registration

	- Application Insights

	- Azure SQL Server

	- Bing search service

2. A copy of the Course Companion app [GitHub repo](https://github.com/OfficeDev/microsoft-teams-apps-course-companion/archive/main.zip)

3. PowerShell with Az-Cmdlets installed (Click [here](https://docs.microsoft.com/en-us/powershell/azure/install-az-ps-msi?view=azps-5.5.0)

## Step 1: Register Azure AD applications

1.  Open the Azure Active Directory panel in the Azure portal. If you are not in the correct subscription, click on 'Directory + subscription' menu at the top and change the subscription from the list of available subscriptions.

2.  Open the App registrations panel.

3.  In the App registrations panel, click New registration. (https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps).

4. Fill in the required fields and create the app registration.

- Name your application - if you are following the template for a default deployment, we recommend "Course Companion".

- Select the Supported account type as Accounts in any organizational directory.

[[/Images/RegistrationPage.png|Azure registration page]]

- Click Register.

- Once it is created, Azure displays the Overview page for the app.

- Copy and save the Application (client) ID value for easy access.. You will use this value later as the Client ID when you register your Microsoft Azure Active Directory application with your bot.

- Also record the Directory (tenant) ID value. You will also use this to register this application with your bot.

[[/Images/OverviewPage.png|Azure registration overview page]]

5.  In the navigation pane, click Certificates & secrets to create a secret for your application.

- Under Client secrets, click New client secret.

- Add a description to identify this secret from others you might need to create for this app, such as bot login.

- Set Expires to Never.

- Click Add.

[[/Images/clientsecret.png|Azure registration secret page]]

- Before leaving this page, copy the secret for easy access. You will use this value later as the Client secret when you register your Microsoft Azure Active Directory application with your bot.

You now have an application registered in Microsoft Azure Active Directory.

At this point you have 3 unique values:

-   Application (client) ID which will be later used during ARM deployment as Bot Client id and in manifest files as  `<<botid>>`

-   Client secret for the bot which will be later used during ARM deployment as Bot Client secret

-   Directory (tenant) ID

We recommend that you copy these values into a text file, using an application like Notepad. We will need these values later.

## Step 2: Create security groups

Please follow the below steps to create a security group on Azure :

Course companion provides authorization for different personas based on security groups provided during deployment. There are majorly 3 security groups that can be added for admin, educator and configurator roles. 

1. Go to the navigation panel and select Azure Active Directory

2. Under the left menu, select "Groups".

[[/Images/SecurityGroup-1.PNG|Security group creation page]]

3. Click on "Add New Group".

4. Add group type as "Security group".

5. Add the group name as "Course companion - Admin".

6. Add group description as "Group to give admin access in app to modify resource and learning modules".

[[/Images/SecurityGroup-2.PNG|Security group admin access]]

7. Add `Members` to the security group. All the members of this security group will have Admin access for the app.

8. Click Create.

9. Go to the group that is created and copy the object Id for quick access at a later stage.

[[/Images/SecurityGroup-3.png|Security group copy object id]]

Repeat the same step for 2 other personas and added members as required. 

## Step 3: Setup .bacpac in storage

Before moving further, please make sure that as a part of pre-requisite you must be having the CourseCompanion zip package code and have installed the required PowerShell packages. 

Please follow the below steps for storage creation:

1. Open the folder downloaded from [GitHub](https://github.com/OfficeDev/microsoft-teams-apps-course-companion/archive/main.zip)

2. In your local machine, open PowerShell in administrator mode and navigate to /Deployment/preparebacpac.ps1.

[[/Images/PowerShell-1.png|Powershell image]]

3. Execute the script.

4. After running the script required resources will get created.

5. We recommend to record and copy these values into a text file, using an application like Notepad. We will need these values later during ARM template deployment.

	- storageAccountName

	- containerName

	- storageAccountKey

	- bacpac file URL


## Step 4: Deploy to your Azure subscription

1.  Click on the "Deploy to Azure" button below.

    [![Deploy to Azure](https://camo.githubusercontent.com/7b9633223ccfac1fa26b9d503ef7741b3357360f23a10100a39924c9fb64ad87/68747470733a2f2f617a7572656465706c6f792e6e65742f6465706c6f79627574746f6e2e706e67)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FOfficeDev%2Fmicrosoft-teams-apps-course-companion%2Fmain%2FDeployment%2Fazuredeploy.json)

2.  When prompted, log in to your Azure subscription.

3.  Azure will create a "Custom deployment" based on the ARM template and ask you to fill in the template parameters.

4.  Select a subscription and resource group.
	- We recommend creating a new resource group.
	- The resource group location MUST be in a data center that supports:
    	- Application Insights

	- For an up-to-date list, click  [here](https://azure.microsoft.com/en-us/global-infrastructure/services/?products=logic-apps,cognitive-services,search,monitor), and select a region where the following services are available:
		- Application Insights

5. Enter a "Base Resource Name", which the template uses to generate names for the other resources.
	- The app service names `[Base Resource Name]`, must be available. For example, if you select `contosocoursecompanion` as the base name, the names `contosocoursecompanion` must be available (not taken); otherwise, the deployment will fail with a conflict error.
	- Remember the base resource name that you selected. We will need it later.

6.  Fill in the various IDs in the template:
    1. **Bot Client ID**: The application (client) ID of the Microsoft Teams Bot app

    2. **Bot Client Secret**: The client secret of the Microsoft Teams Bot app

    3. **Tenant Id**: The tenant ID registered in Step 1. If your Microsoft Teams tenant is the same as the Azure subscription tenant, then we would recommend keeping the default values.

    4. **StorageAccountName**: Storage account name generated from PowerShell script.

    5. **StorageAccountKey**: Storage account key generated from PowerShell script.

    6. **BlobContainerName**: Give the name of the container generated from the PowerShell script.

    7. **bacpac file URL**: Copy the bacpac file URL generated from the PowerShell script.

    8. **Security Group**: Add group object id that we have obtained in Step 2.

	Make sure that the values are copied as-is, with no extra spaces. The template checks that GUIDs are exactly 36 characters.

7. If you wish to change the app name, description, and icon from the defaults, modify the corresponding template parameters.

8. Click on "Review+Create" to start the deployment. It will validate the parameters provided in the template. Once the validation is passed, click on create to start the deployment.

9. Wait for the deployment to finish. You can check the progress of the deployment from the "Notifications" pane of the Azure Portal. It can take more than 10 minutes for the deployment to finish.
[[/Images/Validationpassed.png|Deployment validation screen]]

10. Wait for the deployment to finish. You can check the progress of the deployment from the "Notifications" pane of the Azure Portal. It can take more than 10 minutes for the deployment to finish.

11.  Once the deployment has finished, you would be directed to a page that has the following fields:

-   botId - This is the Microsoft Application ID for the Course Companion bot.
-   appDomain - This is the base domain for the Course Companion Bot.

[[/Images/output.png|ARM deployment output page]]

## Step 5: Set up authentication

1.  Go back to the "App Registrations" page  [here](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps)

2.  Enter the Bot client id created in Step 1 under the Owned applications search box.

3.  Click on the application (this should be the same application registered in step 1)

4.  Under left menu, select  **Authentication**  under  **Manage**  section.

5.  Select 'Accounts in any organizational directory (Any Azure AD directory - Multitenant)' under Supported account types and click "+Add a platform".

6.  On the flyout menu, Select "Web"
[[/Images/Authenticationweb.PNG|Azure registration authentication page]]

7.  Set redirect URL: https://{Appname}.azurefd.net/signin-simple-end
[[/Images/Authentication.PNG|Azure registration sign in page]]

8. On the same flyout menu select Access tokens and ID tokens in the implicit grant.

9. Click Configure.
 
10. Under the left menu, select **Expose an API** under **Manage**.

11. Select the  **Set**  link to generate the Application ID URI in the form of  `api://{BotID}`. Insert your fully qualified domain name (with a forward slash "/" appended to the end) between the double forward slashes and the GUID. The entire ID should have the form of:  `api://fully-qualified-domain-name.com/{BotID}`
	e.g.:  `api://subdomain.example.com:6789/c6c1f32b-5e55-4997-881a-753cc1d563b7`
[[/Images/ExposeanaApi.png|Expose an API]]

12. Select the  **Add a scope**  button. In the panel that opens, enter  `access_as_user`  as the  **Scope name**.

13. Set Who can consent? to "Admins and users"

14.  Fill in the fields for configuring the admin and user consent prompts with values that are appropriate for the  `access_as_user`  scope. Suggestions:

   - Admin consent display name: Course Companion
   - Admin consent description: Allows Teams to call the app’s web APIs as the current user.
   - User consent display name: Teams can access your user profile and make requests on your behalf
   - User consent description:  Enable Teams to call this app’s APIs with the same rights that you have

15.  Ensure that  **State**  is set to  **Enabled**

16.  Select  **Add scope**

   Note: The domain part of the  **Scope name**  displayed just below the text field should automatically match the  **Application ID**  URI set in the previous step, with  `/access_as_user`  appended to the end; for example:

 `api://subdomain.example.com:6789/c6c1f32b-5e55-4997-881a-753cc1d563b7/access_as_user`

17. On the same page in the below section  **Authorized client applications**, you identify the applications that you want to authorize to your app’s web application. Each of the following IDs needs to be entered. Click "+Add a client application" and copy-paste the below id and select checkbox "Authorized scopes". Repeat the step for the second GUID.

	`1fec8e78-bce4-4aaf-ab1b-5451cc387264`  (Teams mobile/desktop application)
	`5e3ce6c0-2b1f-4285-8d4b-75ee78787346`  (Teams web application)

18. Under the left menu, navigate to  **API Permissions**, and make sure to add the following permissions of Microsoft Graph API > Delegated permissions:

	- openid
	- offline_access
	- Group.Read.All
	- profile
	- User.Read
	- User.Read.All

Click on the 'Grant admin consent' button.

**Note:** The detailed guidelines for registering an application for SSO Microsoft Teams tab can be found [here](https://docs.microsoft.com/en-us/microsoftteams/platform/tabs/how-to/authentication/auth-aad-sso)

## Step 6: Create the Teams app package

Create Teams app package:

1. Open the Manifest\manifest.json file in a text editor.

2.   Change the placeholder fields in the manifest to values appropriate for your organization.

-  [developer.name](http://developer.name/)  ([What's this?](https://docs.microsoft.com/en-us/microsoftteams/platform/resources/schema/manifest-schema#developer)  )

-  developer.websiteUrl

-  developer.privacyUrl

-  developer.termsOfUseUrl

-  Manifest Id which is placed just below 'Version' needs to be the same as the one used while deployment.

3.  Replace <botId> placeholder with your Azure Active Directory application's ID from above. This is the same GUID that you entered in the template under "Bot Client ID".

4. Replace all <appDomain> placeholders to AzureFD URL created during deployment. (e.g.  [https://coursecompanion.azurefd.net] )

5. Replace <ApplicationIdURI> with application Id URL created to expose an API page in step 1.

6.  In the "validDomains" section, replace the <appDomain> with your bot App Service's domain. This will be [BaseResourceName].azurefd.net. For example, if you chose "coursecompanion" as the base name, change the placeholder to  `coursecompanion.azurefd.net`.

6.  Create a ZIP package with the manifest.json,color.png, and outline.png. The two image files are the icons for your app in Teams.

-  Name this package coursecompanion.zip.

- Make sure that the 3 files are the _top level_ of the ZIP package, with no nested folders.

## Step 7: Run the apps in Microsoft Teams

1.  If your tenant has sideloading apps enabled, you can install your app by following the instructions  [here](https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/apps/apps-upload#load-your-package-into-teams)

2.  You can also upload it to your tenant's app catalog so that it can be available for everyone in your tenant to install. See  [here](https://docs.microsoft.com/en-us/microsoftteams/tenant-apps-catalog-teams)

3. Install the app (the `CourseCompanion.zip` package) to your team for configurable tabs and to personal scope for resources/learning modules and your learnings.
