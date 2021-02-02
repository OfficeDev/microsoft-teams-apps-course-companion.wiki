# Telemetry

Course companion app logs telemetry to [Azure Application Insights](https://azure.microsoft.com/en-us/services/monitor/). You can go to Application Insights blade of an Azure App Service to view basic telemetry about services, such as requests, failures, dependency errors, custom events, traces etc.

The app integrates with Application Insights to gather bot activity analytics, as described [here](https://blog.botframework.com/2019/03/21/bot-analytics-behind-the-scenes/).

App logs a few kinds of events:

`Events` logs keeps track of application events and also logs the user activities like:

- Click through on number of resources and learning modules created
- Number of resources and learning modules created per week/month
- Total and unique users per month
- Average Response Time

`Exceptions` logs keeps the records of exceptions tracked in the application.

*Application Insights queries:*
- This query returns the total number of unique users of bot.
```
customEvents
| extend User = tostring(customDimensions.userId)
| summarize dcount(User)
```

- This query returns the total number of users who have created learning modules.
```
customEvents
| extend User = tostring(customDimensions.userId)
| project name, User
| where name == "Learning modules - Http Post call succeeded"
| summarize count() by User
```
- This query returns the number of learning modules created per week/month.
```
customEvents
| project name, timestamp
| where name contains "Learning modules - Http Post call succeeded" and (timestamp >= datetime('<<Start date time>>') and timestamp <= datetime('<<End date time>>'))
| summarize count() by name
```

- This query returns the total number of users creating resources.
```
customEvents
| extend User = tostring(customDimensions.userId)
| project name, User
| where name == "Resource- HTTP Post call succeeded"
| summarize count() by User
```

- This query returns the number of resources created per week/month.
```
customEvents
| project name, timestamp
| where name contains "Resources- HTTP Post call succeeded" and (timestamp >= datetime('<<Start date time>>') and timestamp <= datetime('<<End date time>>'))
| summarize count() by name
```

- This query returns total number of times when Add to learning module workflow was initiated.
```
customEvents
| project name, timestamp
| where name == "Resources module - HTTP post call initiated."
| summarize count() by name
```

- This query gives average response time of requests.
```
requests
| summarize avg(duration)
```

