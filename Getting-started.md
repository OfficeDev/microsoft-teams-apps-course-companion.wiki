Using the Course Companion app, educators can easily create, organize and share learning content to create an interactive and collaborative learning experience for students. This is composed of two apps:

1. **Course Companion**: Course Companion lets educators organize learning resources and modules in a central place that offers a visual search-and-browse experience for students. The app makes it easy to save, share, and collaborate around learning content.

2. **Course Companion - Configurator**: Use this app to configure Course Companion, which enables educators to organize learning content in a search-and-browse experience. Here, configure values for Grade, Subject, and Tag, which enable students to easily filter and find relevant learning modules and resources. People who need to maintain configurations like tags, grades, subjects, etc. at an organizational level should be given access to this app.

We recommend you to read the steps outlined below to ensure proper functioning of the app. The topics covered are: 

- App setup for use by configuring the metadata 
- Steps to create/edit a resource 
- Steps to create/edit a learning module 
- Discover new resources/learning modules in the personal app
- Pin a tab in a channel by selecting a learning module
- Share a resource or a learning module using messaging extension
  


### App setup for use

1.	Once the app is available for use in your tenant, add the app so that it can be used to access the metadata configuration settings.
2.	Click on ‘Apps’ shown on the left-hand rail menu.
3.	Click on the option which starts with ‘Built for Contoso’. In your case, you will have your organization name instead of Contoso.
4.	Select 'Course Companion - Configurator' from the list and click on ‘Add’.


We recommend to pin the app to the app bar in Teams to make it easy for users to discover the app. To do this, create an app setup policy and assign it to users. For more details on this, refer [Manage app setup policies in Teams](https://docs.microsoft.com/en-us/microsoftteams/teams-app-setup-policies).

### Configure the metadata


1. Open Course Companion - Configurator by searching for the app icon below the compose message box. If you are not familiar with the app icon, you will be able to check the app name by moving your cursor on top of each icons which exist in the icon tray. 
2. On click of the app icon, a task module will open.
3. If you are not a part of the security group with configuration access specified during installation, you will not be able to access the metadata settings and will see a error message. Use the security group to provide access to people who need to maintain configurations like tags, grades, subjects, etc. at an organizational level should be given access to this app.
4. The task module has 3 sections: 

    - Grade: This is the class or year in in a school, college, or university. Ex: Grade 8 etc.  
    - Subject: A branch of knowledge studied or taught in a school, college, or university. 
    - Tags: Words or snippets used to categorize the resources/learning modules. These tags are also helpful to lookup resources and learning modules pertaining to the search keyword 

5. Configuring these metadata settings is important for the proper functioning of the app as educators would be able to select only the pre-configured values from the list for grade, subject and tags during creation of resources or learning modules.
   
[[/Images/Moderator_1.png|Configurator app messaging extension]]


[[/Images/Moderator_2.png|Configurator app ]]

**Grade**

Grade can be referred to as a grouping of students who attend a specific course or lesson at a school, college, university, or any other educational institution. In the context of the app, you will have to assign a grade to any resource or learning module you create. Please follow the steps below to configure a new grade:

- Click on the ‘Add new’ button. You will see a single textbox input field for the name for the Grade.  
- Enter the name and click on Submit. 
- Please ensure the following conditions are met while adding a grade 
    - The maximum length of a grade is 25 characters.

- If the validations hold good, the new value will be added to the underlying data-source and it will be displayed in the list of grades. Each entry in the list will also contain the name of the user who added/modified the entry most recently and the date on which it was last updated. 
- You will be able to add a maximum of 50 unique grades.  

[[/Images/Moderator_3.png|Add a grade]]

- To edit a grade, select the checkbox for the entry and click on ‘Edit’. You will see the input field with the existing name pre-filled. You can edit it as per your choice and click on ‘Update’. 
- Please ensure the following conditions are met while editing a grade:

	- The maximum length of a grade is 25 characters. 
	- The name should be unique. 

[[/Images/Moderator_4.png|Edit a grade]]

[[/Images/Moderator_5.png|Edit a grade]]

- To delete a grade, you can select one or multiple entries and click on ‘Delete’. 
- You will be able to see a confirmation popup and on click of ‘Confirm’ the selected entries will be deleted. 
> **_Note:_** The entry will not be deleted if it is actively associated with any resource or learning module.

[[/Images/Moderator_6.png|Delete a grade]]

 
 **Subject** 

Subject can be referred to as a branch of knowledge studied or taught at a school, college, university, or any other educational institution. In the context of the app, you will have to assign a subject to any resource or learning module you create. You will be able to configure subjects by clicking on the tab titled ‘Subject’. The steps to add a subject are similar to the steps to add a grade. Please ensure the following conditions are met while adding a subject:  

    - The maximum length of a subject is 25 characters. 
    - You will be able to add a maximum of 500 unique subjects. 

[[/Images/Moderator_7.png|Add a subject]]

- Please ensure the following conditions are met while editing a subject: 

    - The maximum length of a subject is 25 characters.
    - The name should be unique. 

[[/Images/Moderator_8.png|Edit a subject]]

> **_Note:_** The entry will not be deleted if it has been associated with any resource or learning module. 

[[/Images/Moderator_9.png|Delete a subject]]

 
**Tags**

Text snippets used to categorize the topic of the resource.

- You will be able to configure tags by clicking on the tab titled ‘Tag’. The steps to add a subject are similar to the steps to add a grade/subject.
- Please ensure the following conditions are met while adding a tag  

    - The maximum length of a tag is 20 characters.
    - You will be able to add a maximum of 1000 unique tags. 


- Please ensure the following conditions are while editing a tag 

    - The max length of a tag is 20 characters. 
    - The name should be unique. 


- Please note The entry will not be deleted if it has been associated with any resources or learning modules. 


This concludes the app set-up. The basic configuration is completed, and your app is ready for use now. 


## Educators

### Steps to create/edit a resource 

1. You can add a new resource by clicking on the ‘Add new’ button at the top of the tab. On click, a task module as shown in the image below will be displayed.

	[[/Images/Addresource_1.png|Add resource]]

	The input fields seen on the task module are described below:

	- Resource type: Denotes the type of the resource 
	- Grade: Denotes the grade/class of the resource. Educators will be able to search and use only those grades that are configured by the Admins. Only a single grade can be selected from the list
	- Subject: Denotes the subject of the resource. Educators will be able to search and use only those subjects that are configured by the Admins. Only a single subject can be selected from the list
	- Title: The title of the resource 
	- Description: The description of the resource 
	- Link: The Http link of the external web reference. Please note this should be a link that starts with http:// or https:// 
	- Button to upload file: The following types of files are supported 
		- PowerPoint 
		- Excel 
		- Word 
		- PDF 

	Please ensure to upload the same type of file which corresponds to the type of resource selected. For ex - You will not be able to upload an Excel file if the Resource type is selected as Word. The app will display an appropriate error message.

	- Tags: Text snippets used to categorize the topic of the resource. A maximum of 3 tags can be added with a maximum limit of 20 characters per tag. 

2. On click of ‘Next’, you will have the option to select the image that will be a part of the resource tile. The image search is powered by the Bing search API which will help you to scour the web for images. You can search for images based on keywords and the API will return appropriate images. The app uses Bing search APIs that return a set of images which are not copyright protected and match the exact dimensions of the cover image for a tile shown on the tab so as to ensure a consistent tab design. 
	
	[[/Images/Addresource_2.png|Add resource]]

3. Once the image is selected, you can click on ‘Preview’ which will give you a preview of how the tile will look once it is published. You can click on ‘Back’ to make any necessary changes and click on ‘Preview’ again to check if the changes look good.  

	[[/Images/Addresource_3.png|Add resource]] 

4. If the preview looks good, you can click on ‘Publish’ which will save the details in the underlying data-source and the resource tile will be displayed in the discover tab. 

5. You will be able to see the 'Edit' option when you click on ellipsis at the bottom-right corner of the resource tile. You will be able to edit only those resources which you have created. On click, a task module with the same input fields as described above will open with existing information pre-filled. The rest of the workflow is similar to add new resource workflow. 
	> **_Note:_** 
	-	Any new cover image selected will override the previous one and 
	-	If a new file is uploaded while editing, the previously saved file will be deleted from storage


### Steps to create a learning module 

1. You can add a new learning module by clicking on the ‘Add new’ icon at the top of the tab. On click, a task module as shown in the image below will be displayed. 

[[/Images/Addlearningmodule_1.png|Add learning module]] 

	The properties are described below: 

		- Grade: Denotes the grade/class of the learning module. Educators will be able to search and use only those grades that are configured by the Admins. Only a single grade can be selected from the list
		- Subject: Denotes the subject of the resource. Educators will be able to search and use only those subjects that are configured by the Admins. Only a single subject can be selected from the list
		- Title: The title of the learning module
		- Description: Contains the description of the learning module 
		- Tags: Text snippets used to categorize the topic of the learning module. A maximum of 3 tags can be added with a maximum limit of 20 characters per tag. 

2. On click of ‘Next’, you will have the option to select the image that will be a part of the resource tile. The image search is powered by the Bing search API which will help you to scour the web for images. You can search for images based on keywords and the API will return appropriate images.

[[/Images/Addlearningmodule_2.png|Add learning module]] 

3. Once the image is selected, you can click on ‘Preview’ which will give you a preview of how the tile will look once it is published. You can click on ‘Back’ to make any necessary changes and click on ‘Preview’ again to check if the changes look good.  

4. If the preview looks good, you can click on ‘Publish’ which will save the details in the underlying data-source and the learning module will be displayed in the discover tab. 

### Steps to edit a learning module 

1. You will be able to see the 'Edit' option when you click on ellipsis at the bottom-right corner of the learning module tile. You will be able to edit only those learning modules which you have created. On click, a task module with the same input fields as described above will open with existing information pre-filled.


2. Below the input fields, you will be able to see the list of all the resources that have been added to the learning module. Each resource will be associated with a checkbox which will be selected by default.

[[/Images/Editlearningmodule_1.png|Edit learning module]] 

3. If you want to remove resources, then uncheck the corresponding checkbox for the resource. A suggestive message is shown at the bottom of the task module to indicate this to the users.

4. On click of 'Next', you will be able to modify the cover image of the tile. The previous selected image will be shown at the top and selected by default. You can select a different one if you wish to.

[[/Images/Addlearningmodule_2.png|Edit learning module]] 

> **_Note:_** If a new cover image is selected, it will override the previous one. 

5. On click of ‘Preview’, you will be able to see a preview of how the tile will look once it is published in the task module. You can click on ‘Back’ to make any necessary changes and click on ‘Preview’ again to check if the changes look good. 

[[/Images/Editlearningmodule_3.png|Edit learning module]] 

6. If the preview looks good, you can click on ‘Publish’ which will save the details in the underlying data-source and the learning module will be displayed at the top of the discover tab. 


### Adding resources to learning module

1. The option to add a resource to learning module will be present in the fly-out menu on click of ellipsis seen at the bottom-right corner of the resource tile.

[[/Images/Addtolearningmodule_1.png|Add to learning module]] 

2. On click, a task module will open which will contain a list of all the learning modules that you have created that match the grade and subject of the resource. If you have not created any learning modules that match the grade and subject, you will not see any learning modules in the list and it will be indicated with an appropriate message. 

[[/Images/Addtolearningmodule_2.png|Add to learning module]] 

> **_Note:_** 
- You will not be able to add resources to learning modules created by other educators.
- You will be able add resources created by other educators to self created learning modules.

3. You will have the option to add a leaning module from within the workflow. If you choose this option and create the learning module you will be redirected to the Add to learning module task module and see the new learning module available for selection. 

4. You can select a learning module by selecting the appropriate checkbox and click on 'Add'. You will be able to select a single learning module.

5. The resource will be added to the list of resources  of the learning module and you will see an appropriate success message. If the resource already exists as a part of the learning module, you will get an error message.


### Sequence of resources in a learning module

1. Resources will be shown in the exact same order in which you are adding them to a learning module i.e. the first resource added to a learning module will be seen at the 1st position and the second resource at the 2nd position and so on.

2. If you need to reorder the sequence of resources in a learning module then you will need to edit the learning module, delete the resources from the module and add them in the order in which you want them to be displayed.
	


## Students  

### Discover new resources/learning modules in the personal app  

 The personal app has 2 tabs associated with it: 

- Discover: Users will be able to “discover” learning resources and modules added by other users within the organization as tiles in the tab 

- Your learning: This tab would be used as a quick reference to access the resources and learning modules that are bookmarked by users or created by them. 

[[/Images/Discover_1.png|Discover tab]] 


**Discover tab** 

- You can “discover” learning resources and modules added by other users within the organization as tiles. It contains two sections: 

    - Resources: Learning content created by educators. It can be a file such as Microsoft Word document, PowerPoint etc. or an external web reference 
    - Learning modules: Learning modules are a collection related resources which are structured to provide a clear path of learning of relevant topics

[[/Images/Discover_1.png|Discover tab]] 

- You can discover relevant content on the tab based on curriculum or search for resources/learning modules based on your topic of interest. 

[[/Images/Discover_2.png|Discover tab with filters]] 

- You can preserve your filter preferences by clicking the icon to save. The next time you open the app, you will be able to see the same relevant content based on your saved preferences. You can change your filter preferences anytime or reset it to load all the default content. 

[[/Images/Discover_3.png|Discover tab filter preferences]] 

- Click on any tile on the tab to see the detailed view associated with it. If it is a resource, you will be able to see the complete resource description and associated metadata like the cover image, tags, the uploaded file if any, etc. If it is a learning module, you will be able to see the associated metadata and list of all resources associated with it. You will be able to view individual resource details inside a learning module and navigate back to the details screen.
	
[[/Images/Discover_4.png|Resource details]] 

[[/Images/Discover_5.png|learning module details]] 

- You can download the file attached to the resource by clicking on the icon to download or navigate to an external web page on a browser if a link is provided. 

[[/Images/Discover_6.png|File download]] 

- You will also be able to upvote/like a resource by clicking on the thumbs-up icon.

- On click on the ellipsis at the bottom right corner of the tile, you will see the following options in a fly-out menu:

	- Add to learning module: This option is only available for Resources. This will allow you to add the resource to a learning module associated with the same subject and grade. If a learning module with the same subject and grade is not available, you will be able to see a message which indicates that a learning module with the same subject and grade does not exist currently. In such a scenario, you will have the option to create a new learning module and return back to the Add to learning module workflow to select the newly added learning module and add the resource to it. 

	- Add to Your learning: This option will bookmark the resource/learning modules and will be visible in Your learnings tab for self-paced learning.

	- Edit: This option will let you edit the details of the resource or learning module 

	- Delete: This option will delete the resource/learning module 

[[/Images/Discover_7.png|Discover tab fly-out menu]] 

 
**Your learning**

This tab would be used for quick reference to access the resources and learning modules that are bookmarked by users. Educators will also be able to toggle to 'Created by' view to find the resources or learning modules added by them.

[[/Images/Yourlearning_1.png|Your learning]] 

- By default, you will be able to see the resources/learning modules that have been bookmarked by you in the Discover tab. 

- The toggle button at the top of the tab will let you switch the tab content between learning resources which you have bookmarked and learning resources created by you. Only educators would be able to see this button as students will not have the provision of creating learning resources. 

[[/Images/Yourlearning_2.png|Your learning]]
 
### Pin a tab in a channel

1. Navigate to the team and appropriate channel in which you want to pin the tab. 

2. Click on the ‘+’ icon at the top of the channel. It will show you a list of Apps that are available for you to pin as a tab.
[[/Images/ConfigureTab_1.png|Configure channel tab]]

3. Select Course Companion from the list and click on 'Add'.
[[/Images/ConfigureTab_2.png|Configure channel tab]]

4. In the resulting step you will see the following input options
    - Search and select Grade and Subject  
    - Search for the learning module name, select it, and click on Save. You will be able to search for only those modules that are associated with the selected subject and grade 
	- On click of Save, the tab will be pinned in the channel. The structure of the tab will be similar to Discover tab but it will not contain any filter options

[[/Images/pin_4.png|Configure channel tab]]

[[/Images/pin_5.png|Configure channel tab]]

### Share a resource or a learning module using the messaging extension

1.	Open the messaging extension by clicking on the app icon below the compose message box.
2.	The messaging extension will have two tabs - one each for Resources and Learning modules, respectively.
3.	Each entry in the messaging extension will contain the title, grade and subject of the learning resource.

[[/Images/Messagingextension_1.png|Messaging extension]]

4.	On click of an entry, an adaptive card with the learning resource details will be displayed inside the message box. You can add an accompanying message with the adaptive card. The CTA button titled ‘View details’ will not be clickable inside the compose message box.

[[/Images/Messagingextension_2.png|Messaging extension]]

5.	Once you click ‘Send’, you will be able to see the adaptive card sent in the chat scope.

[[/Images/Messagingextension_3.png|Messaging extension]]

6.	Other members who are a part of the channel, group or personal message in which the card has been sent will be able to interact with it. On click of ‘View details’, the details pertaining to the learning resource will be shown.

[[/Images/Messagingextension_4.png|Messaging extension]]
