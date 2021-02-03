
[[/Images/CourseCompanionSolutionArchitecutre.png|Solution architecture]]

**Course companion App** 

This is a web application built using the [Bot Framework SDK v4 for .NET](https://docs.microsoft.com/en-us/azure/bot-service/bot-service-overview-introduction?view=azure-bot-service-4.0) and [ASP.NET Core 3.1](https://docs.microsoft.com/en-us/aspnet/core/?view=aspnetcore-3.1).

**Azure solution**  
- The app service implements the bot and messaging extension experience by providing endpoints for user communication. The app service hosts the react app in order to display resouces and learning modules created by users in the Teams tab. Users can add/update and delete resources/ learning modules, upvote and add them to post to Your learning tab for quick access.
- App endpoint is registered as messaging endpoint in the bot registration portal and provides an endpoint /api/messages to process bot and messaging extension requests/response.
- App service hosts React application for tabs and provide custom APIs in the back-end for fetching and storing data securely.
- Single Sign-On experience is implemented in React application for seamless user authentication.

**Azure bot service** 

Azure bot service is developed using BOT SDK v4. The web app endpoint is registered as messaging endpoint in the bot registration portal.

**Azure SQL storage**  

Provides the persistent storage for storing application and user entities. The database is used to handle below features of app :- 
- Application content i.e. resources, learning modules, subject and grade along with associated properties. 
- File attachment details - the actual file will be uploaded in Azure Blob but the attachment metadata will be maintained in DB. 

**Azure blob storage**
Provides storage where the files uploaded as a part of resources are maintained. 
- Each resource will be added in respective folder (container) of resource. Azure blob storage does not have any limitations on number of containers and can handle 20K requests per second. 
- Only a single file will be present at a given instant. Updates will cause the previous file to be deleted.
- Application allows max up to 4 MB files to be uploaded into blob storage and uses SAS token to secure the storage calls between server and client.

**Bing congnitive services**
- Application leverages Azure cognitive services for [Bing Image Search APIs v7](https://docs.microsoft.com/azure/cognitive-services/Bing-Image-Search/overview)
- Application uses the C# SDK to search and parse the image search results. The application will provide a default image dimension suited to fit in UI as search parameters.  
- The query parameters can be easily modified and extended as per requirement.

**Azure Key-vault**
- Application secrets are stored in Azure key-vault set up during resource creation (ARM deployment) and provides access to Azure web app service. 

**Application Insights** 

Provides the telemetry and logging for application information, warning, and errors. App insights will also track the user interactions and page views. 
- Each log will have a request id and user id saved along with method name (wherever applicable)
- Application insights will be used both at server and client side. 

Details are provided in [Telemetry](https://github.com/OfficeDev/microsoft-teams-apps-course-companion/wiki/Telemetry) section.