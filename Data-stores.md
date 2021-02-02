The app uses the following datastore:

All these resources are created in your Azure subscription. None are hosted directly by Microsoft.

- **Azure SQL Database**
    - [Grade] to store all the unique grades which are added by App Admins
    - [Subject] to store all the unique subject names which are added by App Admins
    - [Tag] to store all the unique tags which are added by App Admins
    - [LearningModule] to store associated metadata related to a learning module
    - [LearningModuleTag] to store the mapping between tags and learning modules
    - [LearningModuleVote] to store the user upvotes for learning modules
    - [Resource]  to store associated metadata related to a resource 
    - [ResourceTag] to store the mapping between tags and resources
    - [ResourceVote] to store the user upvotes for resource
    - [ResourceModuleMapping] to store the mapping between learning module and resources
    - [TabConfiguration] to store channel tab metadata 
    - [TeamDetail] to store individual team information in which the app is installed
    - [UserLearningModule] to store the user bookmarked learning module mapping
    - [UserResource] to store the user bookmarked learning module mapping
    - [UserSetting] to store user selected filter preferences

    
## SQL Database tables

**1. Grade**

This table has the following columns:

|Column Name|Comment |
|--|--|
|id| Auto generated unique identifier for the table|
|gradeName| Name of the grade|
|createdBy| Azure Active Directory object identifier of user who has created the record|
|updatedBy| Azure Active Directory object identifier of user who has updated the record|
|createdOn| Date time offset details when record is created|
|updatedOn| Date time offset details when record is updated|

**2. subject**

This table has the following columns:

|Column Name|Comment |
|--|--|
|id|Auto generated unique identifier for the table|
|subjectName|Name of subject|
|createdOn|Date time offset details when record is created |
|updatedOn| Date time offset details when record is updated|
|createdBy| Azure Active Directory object identifier of user who has created the record |
|updatedBy|Azure Active Directory object identifier of user who has updated the record|

**3. Tag**

This table has the following columns:

|Column Name|Comment |
|--|--|
|id|Auto generated unique identifier for the table |
|tagName| The tag value|
|createdOn|Date time offset details when record is created |
|updatedOn|Date time offset details when record is updated|
|createdBy|Azure Active Directory object identifier of user who has created the record |
|updatedBy| Azure Active Directory object identifier of user who has updated the record|

**4. LearningModule**

This table has the following columns:

|Column Name|Comment |
|--|--|
|id| Auto generated unique identifier for the table|
|title|Title of the learning module|
|description| Description of the learning module|
|subjectId| Subject associated with the learning module|
|gradeId| Grade associated with the learning module|
|imageUrl| Cover image url for learning module|
|createdBy| Azure Active Directory object identifier of user who has created the record|
|updatedBy| Azure Active Directory object identifier of user who has updated the record|
|createdOn|Date time offset details when record is created |
|updatedOn|Date time offset details when record is updated |

**5. LearningModuleTag**

This table has the following columns:

|Column Name|Comment |
|--|--|
|id|Auto generated unique identifier for the table |
|learningModuleId |Unique identifier of a learning module |
|tagId|Unique identifier of the tag associated with the learning module |

**6. LearningModuleVote**

This table has the following columns:

|Column Name|Comment |
|--|--|
|id|Auto generated unique identifier for the table  |
|moduleId|Unique identifier of a learning module|
|userId|Azure Active Directory object identifier of user who has liked/upvoted the learning module |
|createdOn| Date time offset details when user has recorded the like/upvote |

**7. Resource**

This table has the following columns:

|Column Name|Comment |
|--|--|
|id|Auto generated unique identifier for the table |
|title|Resource title |
|description|Resource description |
|subjectId|Subject associated with resource |
|gradeId|Grade associated with resource|
|imageUrl|Cover image url for resource|
|linkUrl| External document link which contains additional details for the resource|
|attachmentUrl| Document attached with the resource|
|createdOn|Date time offset details when user has created the record |
|updatedOn|Date time offset details when user has updated the record |
|createdBy|Azure Active Directory object identifier of user who has created the record |
|updatedBy|Azure Active Directory object identifier of user who has updated the record |
|resourceType|The type of the resource |

**8. ResourceModuleMapping**

This table has the following columns:

|Column Name|Comment |
|--|--|
|resourceId| Unique identifier of a resource|
|learningModuleId|Unique identifier of the learning module in which the resource referenced by resourceId is added |

**9. ResourceTag**

This table has the following columns:

|Column Name|Comment |
|--|--|
|id| Auto generated unique identifier for the table|
|resourceId| Unique identifier of a resource |
|tagId|Unique identifier of the tag associated with the resource |

**10. ResourceVote**

This table has the following columns:

|Column Name|Comment |
|--|--|
|id| Auto generated unique identifier for the table|
|resourceId|Unique identifier of a resource |
|userId| Azure Active Directory object identifier of user who has liked/upvoted the resource|
|createdOn|Date time offset details when user has recorded the like/upvote|

**11. TabConfiguration**

This table has the following columns:

|Column Name|Comment |
|--|--|
|id| Auto generated unique identifier for the table|
|teamId|Team Id in which the channel tab is configured |
|channelId| Channel Id in which the  tab is configured|
|learningModuleId|Unique identifier of Learning module selected while configuring the channel tab |
|createdOn| Date time offset details when user has configured the channel tab|
|updatedOn|Date time offset details when user has updated the channel tab |
|createdBy|Azure Active Directory object identifier of user who has craeted the record |
|updatedBy|Azure Active Directory object identifier of user who has updated the record |

**12. TeamDetail**

This table has the following columns:

|Column Name|Comment |
|--|--|
|id| Auto generated unique identifier for the table|
|teamId| Team Id |
|BotInstalledOn| Date time offset details when user has installed the app in the team|

**13. UserLearningModule**

This table has the following columns:

|Column Name|Comment |
|--|--|
|id|Auto generated unique identifier for the table |
|userId| Azure Active Directory object identifier of the user who has bookmarked the learning module|
|learningModuleId| Unique identifier of the learning module |
|createdOn|Date time offset details when user has bookmarked the learning module  |

**14. UserResource**

This table has the following columns:

|Column Name|Comment |
|--|--|
|id|Auto generated unique identifier for the table |
|userId| Azure Active Directory object identifier of user who has bookmarked the resource |
|resourceId| Unique identifier of the resource|
|createdOn| Date time offset details when user has bookmarked the resource |

**15. UserSetting**

This table has the following columns:

|Column Name|Comment |
|--|--|
|userId|Azure Active Directory object identifier of user who has saved the filter preferences |
|resourceGradeIds| User selected resource grade filters |
|resourceSubjectIds| User selected resource subject filters |
|resourceTagIds| User selected resource tag filters |
|resourceAuthorIds| User selected resource author filters |
|moduleGradeIds|User selected learning module grade filters |
|moduleSubjectIds|User selected learning module subject filters |
|moduleTagIds|User selected learning module tag filters |
|moduleAuthorIds|User selected learning module author filters |